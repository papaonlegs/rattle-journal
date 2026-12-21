# rattle-journal

A durable append-only journal for [Rattle](https://github.com/anthropics/rattle):
framing, CRC-32C, torn-tail recovery, and the atomic-snapshot dance.

Rattle has no embedded database and no durable storage library. What it *does*
have is the entire syscall surface the job needs — `OpenOptions::append`,
`File::sync_all`, `File::sync_data`, `File::lock`, and a `rename` that lowers to
`renameat2` with flags 0, which is POSIX atomic replace-over-existing. This crate
is the **discipline** around those, which is the part that is easy to get wrong
and hard to notice you got wrong.

> **Status: experimental.** The pure half is proved total and panic-free. The IO
> half implements the standard recipe and is tested against simulated crashes.
> Neither is a crash-consistency theorem, and neither has had outside review.

## What durability actually requires

Four things, and implementations routinely miss the fourth:

1. Append with `O_APPEND`, so concurrent appends cannot interleave inside a record.
2. `sync_all` **after** the write. **`<File as Write>::flush` is a no-op in Rattle** — it returns `Ok(())` with no syscall — so code that relies on it has a journal which reports success and loses data on power failure.
3. For a snapshot: write a scratch file, **sync it**, then `rename` over the destination. The rename is atomic, so a reader sees the old file or the new one, never half of one.
4. **Then fsync the directory.** Until the directory entry is flushed, a crash can bring back the old file — or no file — even though every call returned success.

## Use

```starlark
bazel_dep(name = "rattle_journal", version = "0.1.0")
```

```rattle
use rattle_journal::{append, append_all, read_log, truncate_to, checkpoint};

// One record, durable when this returns.
append("/var/lib/app/audit.log", record)?;

// Several records under a single fsync: all of them or none.
append_all("/var/lib/app/audit.log", &records)?;

// At startup.
let state = read_log("/var/lib/app/audit.log")?;
for record in state.records { /* apply */ }
if state.stopped != Stopped::Clean {
    truncate_to("/var/lib/app/audit.log", state.good_bytes)?;
}
```

### API

```rattle
// Pure, #[total]
pub fn crc32c(data: &[u8]) -> u32
pub fn frame(payload: &[u8]) -> Option<Vec<u8>>
pub fn frame_all(payloads: &Vec<Vec<u8>>) -> Option<Vec<u8>>
pub fn recover(log: &[u8]) -> Recovered
pub fn stopped_name(s: &Stopped) -> &'static str

// IO, #[unconfined]
pub fn append(path: &str, payload: &[u8]) -> io::Result<()>
pub fn append_all(path: &str, payloads: &Vec<Vec<u8>>) -> io::Result<()>
pub fn read_log(path: &str) -> io::Result<Recovered>
pub fn truncate_to(path: &str, good_bytes: usize) -> io::Result<()>
pub fn write_atomically(path: &str, scratch: &str, dir: &str, bytes: &[u8]) -> io::Result<()>
pub fn checkpoint(snapshot: &str, scratch: &str, log: &str, dir: &str, bytes: &[u8]) -> io::Result<()>
pub fn sync_dir(dir: &str) -> io::Result<()>
pub fn lock_exclusive(path: &str) -> io::Result<File>

pub enum Stopped { Clean, TornTail, Corrupt, TooLong }
pub struct Recovered { records: Vec<Vec<u8>>, good_bytes: usize, stopped: Stopped }
```

## Decisions worth knowing about

**Transactions come free.** `append_all` puts several records behind one fsync.
A reader stops at the first incomplete frame, so a batch is either entirely
present or entirely absent — which means a change spanning two tables cannot be
observed half-applied. No transaction manager, no locking protocol.

**A torn tail stops the read; it does not skip.** If a record is unreadable, the
records after it cannot be known to belong to the same history. Skipping would
present a hole as a complete account of events, which for an audit trail is the
worst available behaviour.

**`TornTail` and `Corrupt` are different answers.** A torn tail is the expected
state after a power cut and needs no alarm. A checksum mismatch in a complete
record is not expected and should wake somebody. Collapsing them into one error
means an operator cannot tell a normal restart from bit rot.

**`frame` refuses an oversized payload rather than taking a precondition.** A
`requires` clause would push an obligation onto every caller; silently
truncating would make the journal lie about what happened, which is the one
thing it must never do.

**Snapshot before truncate, and replay must be idempotent.** `checkpoint` writes
the snapshot first, then empties the log. The other order has a window where a
crash loses everything. This order's worst case is a snapshot plus a log still
holding records already in it — harmless *if* replay is idempotent. That is not
an optimisation; it is what makes the order safe.

**The length cap is not paranoia.** The length field is four bytes read from a
file a crash may have truncated mid-write, so it is attacker-shaped even with no
attacker present. Without `MAX_RECORD`, four bytes can request a 4 GiB
allocation.

## What is proven, and what is only tested

**Proven** (`#[total]` on every pure function): framing, CRC-32C and `recover`
terminate and cannot panic on any input. For a parser whose job is reading the
tail of a file that a crash truncated, that is the property worth having — and
the compiler found two real defects while discharging it, both in code that had
looked fine:

- A bounds check written `body + size > log.len()`, where that sum is itself what overflows, formed from a length the *file* supplied. Now a subtraction.
- A `payload.len() as u32` cast with nothing bounding the length.

**Not proven, and cannot be here:** the IO half. Rattle's `#[total]` excludes IO
because a syscall may block, so those functions are `#[unconfined]` and their
correctness rests on the kernel honouring fsync. Nothing in this crate is a
crash-consistency theorem.

**Tested:** 24 cases, self-checking, exits non-zero on failure.

```bash
bazel run //tests/cases:cases -- /tmp/journal-test
```

| Group | What it checks |
|---|---|
| CRC-32C | `crc32c("")`, the standard check value `crc32c("123456789") == 0xe3069283`, and that it is *not* the IEEE polynomial gzip uses |
| Framing | header size, round-trip, empty log |
| **Crash simulation** | a cut mid-record keeps every earlier record; a cut inside a header; `good_bytes` lands just past the last whole record; a flipped bit reads as `Corrupt` not `TornTail`; a 4 GiB length is refused not allocated; 512 bytes of noise yield nothing |
| On disk | append order, a missing log is empty rather than an error, batched append, atomic replace over an existing file with no scratch left behind, checkpoint, and — **the one that matters** — that truncating a torn tail lets later appends be read instead of silently discarded |

That last case is the subtle one. Leave a torn tail in place and the next append
writes a perfectly good record straight after a partial frame; every future read
then stops at the partial frame and never sees anything written afterwards. The
data is on disk and permanently invisible.

## Licence

MIT.
