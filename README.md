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
4. **Then fsync the directory**, and likewise after making a log. Until the directory entry is flushed, a crash can bring back the old file — or no file — even though every call returned success.

## Use

```starlark
bazel_dep(name = "rattle_journal", version = "0.3.1")
```

```rattle
use rattle_journal::{Stopped, append, append_all, read_log, truncate_to};

// One record, durable when this returns.
append("/var/lib/app/audit.log", record)?;

// Several records as one batch frame, under a single fsync: after a crash,
// all of them or none.
append_all("/var/lib/app/audit.log", &records)?;

// At startup.
let state = read_log("/var/lib/app/audit.log")?;
for record in state.records { /* apply */ }
match state.stopped {
    Stopped::Clean => {}
    // A crash cut the last write short. Remove it, or later appends are lost.
    Stopped::TornTail => truncate_to("/var/lib/app/audit.log", state.good_bytes)?,
    // Damage, not a crash. Cutting here would delete every record after it.
    Stopped::Corrupt | Stopped::TooLong => return Err(io::Error::from(io::ErrorKind::InvalidData)),
}
```

### API

```rattle
// Pure, #[total]
pub fn crc32c(data: &[u8]) -> u32
pub fn frame(payload: &[u8]) -> Option<Vec<u8>>
pub fn frame_all(payloads: &Vec<Vec<u8>>) -> Option<Vec<u8>>    // plain records; not crash-atomic
pub fn frame_batch(payloads: &Vec<Vec<u8>>) -> Option<Vec<u8>>  // one batch frame; crash-atomic
pub fn recover(log: &[u8]) -> Recovered
pub fn stopped_name(s: &Stopped) -> &'static str
pub fn scratch_name(path: &str) -> String

// IO, #[unconfined]
pub fn append(path: &str, payload: &[u8]) -> io::Result<()>
pub fn append_all(path: &str, payloads: &Vec<Vec<u8>>) -> io::Result<()>
pub fn read_log(path: &str) -> io::Result<Recovered>                // a missing file is an empty log; any other failure is an error
pub fn read_from(path: &str, from: usize) -> io::Result<Recovered>  // what was appended after an earlier read's good_bytes
pub fn read_first(path: &str) -> io::Result<Option<Vec<u8>>>        // only the first record
pub fn truncate_to(path: &str, good_bytes: usize) -> io::Result<()>
pub fn write_atomically(path: &str, scratch: &str, dir: &str, bytes: &[u8]) -> io::Result<()>
pub fn checkpoint(snapshot: &str, scratch: &str, log: &str, dir: &str, bytes: &[u8]) -> io::Result<()>
pub fn sync_dir(dir: &str) -> io::Result<()>
pub fn lock_exclusive(path: &str) -> io::Result<File>

pub const HEADER_LEN: usize = 8;
pub const MAX_RECORD: usize = 16 * 1024 * 1024;
pub const BATCH_FLAG: u32 = 0x8000_0000;

pub enum Stopped { Clean, TornTail, Corrupt, TooLong }
pub struct Recovered { records: Vec<Vec<u8>>, good_bytes: usize, stopped: Stopped }
```

## Changes in 0.3.1

- **The first append to a new log syncs its folder too.** Syncing a file doesn't
  promise that its name lasts. The common Linux filesystems are believed to keep
  it anyway, but POSIX doesn't say so. A folder that you may use but not read
  can't be synced; that is left to whoever made it.
- **Zeros at the front of a half-written last record are no longer empty
  records.** 0.3.0 dealt with a log that ends in zeros. If a later part of the
  record had arrived, the zeros before it still read as records. The cost is the
  same as in 0.3.0: real empty records from 0.1 or 0.2 just before a torn or
  damaged record are not returned either. And if a disk later loses the front
  of the very last record, that looks like a crash too.

## Changes in 0.3.0

- **`read_log` no longer hides errors.** Before, any failure to open the file
  (permissions, too many open files, a failing disk) came back as an empty log,
  and a caller that then wrote a snapshot could replace good data with nothing.
  Now only a missing file is an empty log. Everything else is an error.
  **Who is affected:** everyone who calls `read_log` from 0.1.0, 0.2.0 or 0.2.1,
  directly or through another module. **What to do:** depend on 0.3.0; the calls
  are the same. If your program knows the file must exist, call `read_from(path,
  0)` instead, for which a missing file is an error too.
- **Zero bytes at the end of a log are a torn tail.** Some filesystems can keep
  a file's new length after a crash without its contents. Eight zero bytes used
  to read as an empty record, so such a tail became made-up records. Empty
  records are now written as a batch of one, which 0.2 can read too. The cost:
  empty records at the very end of a log written by 0.1 or 0.2 are no longer
  returned, because they look exactly the same. Empty records with anything
  after them read as before.
- **A damaged length in the last record is `Corrupt`.** It used to read as a
  torn tail. Further up in a log it still does; see "The length is not covered"
  below.
- `write_atomically` removes its scratch file when it fails, so a full disk is
  not left fuller.
- `read_from` and `read_first` are new. CRC-32C uses a table; its values are
  the same.

Logs and snapshots written by 0.1 and 0.2 are read as they are, with that one
exception. The other way round, 0.2 reads everything 0.3 writes, and 0.1 stops
with `TooLong` at a batch or an empty record.

**The README's start-up example was wrong before 0.3.0.** It cut the log back
whatever had stopped the read, so one damaged record made it delete every record
after it. If you copied it, cut only on `TornTail`, as in the example above.

## Decisions worth knowing about

**A batch is one frame.** `append_all` writes its records as a single *batch
frame*: one length, one CRC, and a payload that is the records' own frames back
to back. `recover` hands them back as ordinary records, so callers see exactly
the payloads they appended. Because the whole batch sits under one length and
one CRC, a crash that persists part of it leaves a torn tail that recovery drops
entire, and `good_bytes` points before the batch — a change spanning two tables
cannot be observed half-applied. The test suite cuts a three-record batch at
every byte to check this.

Versions before 0.2.0 claimed this without delivering it. They framed each
record separately behind one `write_all` and one `sync_all`; a crash can persist
any prefix of that write, and the reader keeps every whole record before a torn
one, so a batch could come back half-applied.

A batch frame is marked by the top bit of its length field (`BATCH_FLAG`).
Lengths never exceed `MAX_RECORD`, so that bit was never set by an older
version: **every log 0.1.0 wrote reads the same under 0.2.0.** The other
direction does not hold. A 0.1.0 reader meeting a batch frame sees a length past
the maximum and stops with `TooLong` — it refuses the batch rather than
half-reading it, but it cannot read past it. A one-record `append_all` is
written as a plain record, which any version reads, unless that record is empty.

A batch is bounded like a record: the framed batch, eight header bytes per
record included, must fit in `MAX_RECORD`, or `append_all` returns
`InvalidInput`. A batch frame whose CRC matches but whose insides are not whole
frames cannot come from a crash, so it is `Corrupt`, and none of it is kept.

`frame_all` still produces plain records back to back. That is right for a file
written whole and published with `write_atomically`, such as a snapshot, and
wrong for appending a batch to a live log; use `frame_batch` (or `append_all`)
for that.

**A torn tail stops the read; it does not skip.** If a record is unreadable, the
records after it cannot be known to belong to the same history. Skipping would
present a hole as a complete account of events, which for an audit trail is the
worst available behaviour.

**`TornTail` and `Corrupt` are different answers.** A torn tail is the expected
state after a power cut and needs no alarm. A checksum mismatch in a complete
record is not expected and should wake somebody. Collapsing them into one error
means an operator cannot tell a normal restart from bit rot.

**The length is not covered by the checksum.** If a length is damaged so that it
runs past the end of the log, the read stops there with `TornTail`, as if
everything after it were one unfinished record. In the last record this is told
apart: the rest of the log then matches the checksum, and the answer is
`Corrupt`. Further up it is not, and cutting such a tail deletes good records. A
caller that can recognise its own records should look for one in the tail before
it cuts; rattle-store does.

**Some crash states read as `Corrupt`.** If a filesystem keeps a file's new
length after a power cut but only some of its last pages, a half-written last
record can have zeros inside it. It then fails its checksum. No record that was
acknowledged is lost, but the reader can't tell this from damage and says so.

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

**Proven** (`#[total]` on every pure function): framing, batch framing, CRC-32C
and `recover`, batch unpacking included, terminate and cannot panic on any
input. For a parser whose job is reading the tail of a file that a crash
truncated, that is the property worth having — and
the compiler found two real defects while discharging it, both in code that had
looked fine:

- A bounds check written `body + size > log.len()`, where that sum is itself what overflows, formed from a length the *file* supplied. Now a subtraction.
- A `payload.len() as u32` cast with nothing bounding the length.

**Not proven, and cannot be here:** the IO half. Rattle's `#[total]` excludes IO
because a syscall may block, so those functions are `#[unconfined]` and their
correctness rests on the kernel honouring fsync. Nothing in this crate is a
crash-consistency theorem.

**Tested:** 56 cases (55 as root, which may read anything), self-checking, exits non-zero on failure.

```bash
bazel run //tests/cases:cases -- /tmp/journal-test
```

| Group | What it checks |
|---|---|
| CRC-32C | `crc32c("")`, the standard check value `crc32c("123456789") == 0xe3069283`, that it is *not* the IEEE polynomial gzip uses, and that every table entry and every length from 0 to 256 bytes agrees with a bit-at-a-time version |
| Framing | header size, round-trip, empty log |
| **Crash simulation** | a cut mid-record keeps every earlier record; a cut inside a header; `good_bytes` lands just past the last whole record; a flipped bit reads as `Corrupt` not `TornTail`; a damaged length in the last record reads as `Corrupt`; a 4 GiB length is refused not allocated; 512 bytes of noise yield nothing |
| Zero tails, empty records | 1 to 40 zero bytes after the last record are a torn tail; a log of only zeros has no records; zeros at the front of a half-written last record are not records; empty records survive at the end of a log, in a batch and in `frame_all`; an empty record from 0.2 with a record after it reads as before |
| Reading | a log behind a bad path, a folder in its place, one that opens but can't be read, and one without permission are each an error; `read_from` returns only what was appended since, counts `good_bytes` from the start of the file, and refuses a file that has become shorter; `read_first` gives the first record, or `None` if it is damaged or cut |
| On disk | append order, a missing log is empty rather than an error, batched append, atomic replace over an existing file with no scratch left behind, not even when the disk is full, checkpoint, and — **the one that matters** — that truncating a torn tail lets later appends be read instead of silently discarded |
| **Batch atomicity** | a cut at *every byte* inside a three-record `append_all` batch leaves none of it, with `good_bytes` before the batch; the whole batch reads back in order; a record appended after a batch reads after it |
| Compatibility | a log of plain records as 0.1.0 wrote reads as before; a one-record batch is byte-for-byte a plain record; a batch frame's length field reads as past the maximum to a 0.1.0 reader |
| Damaged batches | a CRC-valid batch whose insides do not parse is `Corrupt` and keeps nothing; a flipped bit inside a batch is `Corrupt` and keeps nothing of it; a batch past `MAX_RECORD` once framed is refused |

The harness is plain Rattle (since 0.2.1). Every check over bytes in memory
(CRC, framing, the crash simulations, the cut at every byte of a batch,
compatibility, damaged batches) is a `#[total]` function, so the build proves
those checks can't panic or hang. The on-disk cases need IO and are
`#[unconfined] #[partial]`, like `main`; an IO error is reported as a failed
case. These planted bugs were each caught (exit 1) and then reverted:

- `append_all` writing plain frames (`frame_all`) instead of one batch frame,
  which is the 0.1.0 behaviour: 4 cases fail, starting with the cut at every
  byte;
- `recover` calling a checksum mismatch a torn tail: both flipped-bit cases
  fail;
- `read_log` treating every open error as an empty log (0.2's behaviour): the
  reading cases fail;
- `recover` reading a zero tail as empty records (also 0.2's): 2 cases fail;
- one wrong bit in one entry of the CRC table: the table case fails.

The torn-tail repair is the subtle case. Leave a torn tail in place and the next append
writes a perfectly good record straight after a partial frame; every future read
then stops at the partial frame and never sees anything written afterwards. The
data is on disk and permanently invisible.

## Licence

MIT.
