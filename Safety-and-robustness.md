# Safety and robustness

PRA's first rule: the original comes back byte for byte, or nothing is
written. This page says what that means in practice, measured.

## Against packPNM

On 15/11/2026, on 20 Netpbm and BMP files both take (6.8 MB: PBM, PGM,
PPM, 1 to 32-bit BMP), PRA (the release after 0.1.0) and packPNM 1.6d:

| | PRA | packPNM 1.6d |
|---|---|---|
| 4,000 single-bit flips in the compressed file: a wrong file given back without an error | **0** | 3,745 |
| stores a hash of the original | **yes** (BLAKE3-128) | no |
| checks its output before writing it, by default | **yes** | no (`-ver` asks for it) |
| writes through a symbolic link at the output's name | **no** | no (it takes another name, `x_.prw`) |
| killed while writing: a partial file under the output's name | **no** | yes (425 KB to 1.6 MB of a 3.0 MB `.prw`, killed after 0.3 to 1.5 s) |
| written promise that its files keep opening | not yet (below) | no |

How: each file compressed once by each tool; then 200 flips per file, each
one bit at a random place of a fresh copy of the compressed file, which is
then decompressed. A flip counts when the tool ends without an error and
gives back a file that is not the original. PRA refuses every damaged
stream (the size or the BLAKE3-128 does not match, or the stream does not
decode); packPNM gives back a different image almost every time, because
nothing in its file says what the original was. The killing: `kill -9` at
several moments of a 7.4 MB PPM's compression, then a look at the output's
name. Script: [tools/flips.py](https://github.com/YadeWira/PRA/blob/master/tools/flips.py).

## By design

- **A stored hash and size.** The `.pra` keeps the original's size and
  BLAKE3-128; `x` and `t` check both before anything is written.
- **Decode and compare before writing.** `a` decodes each band of its
  stream while it codes it, on a thread of its own, and compares; every
  run-length or PackBits coding is rebuilt from the pixels and the writer's
  choices and compared too. Only then is the `.pra` written (`--no-verify`
  skips the model's check, never the rebuild's).
- **A temporary that takes its name only when whole.** Every output is
  written as `.pra-tmp-PID-N` in the same directory, flushed to the disk,
  then renamed (the directory flushed after): after a crash or a power cut
  the output is whole or not there. Ctrl-C, SIGTERM, SIGHUP and SIGPIPE
  delete the temporaries being written; what a `kill -9` leaves is named by
  the next run there and deleted with `--clean-temps`. `pas/tests/cli.sh`
  holds a write at its fsync with strace and sends each signal there.
- **No links followed.** An output is created new (`O_EXCL`), never opened:
  a symbolic or hard link with its name is replaced only with `-f`, and
  never written through.
- **A clean refusal.** What PRA does not understand it refuses with a
  reason (`not an image PRA takes (unsupported variant)`); a file it takes
  but cannot make smaller is stored as it is (at most 52 bytes more).
- **Fuzzed.** The decoder is fed damaged streams at every change
  (`pas/tests/fuzz_decode.pas`: bytes changed, cut, inserted, taken out; a
  short run in the suite, 200,000 before a release): no exception, never
  more than the cap. Every unit is built with range and overflow checks in
  the tests.
- **Versions.** Every stream and container carries its version; a release
  refuses one it does not know (`FutureVersion`), never reads it as
  something else. The formats are not fixed yet: a 0.9.x release will fix
  them ([doc/STABILITY.md](https://github.com/YadeWira/PRA/blob/master/doc/STABILITY.md)).

## What it does not do

- **Repair.** A damaged `.pra` is refused; `--keep-corrupt` keeps what
  decoded under another name. Keep backups, or put `.pra` files in an
  archiver with recovery records.
- **Authenticate.** The hash catches accidents, not tampering.
