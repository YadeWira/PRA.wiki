# FAQ

**Is it lossless?**
Yes, byte for byte: the whole file comes back, header, comments, padding
and whatever follows the image included. `a` decodes its own stream and
compares it with the input before writing; `x` checks the size and the
BLAKE3-128 the `.pra` stores.

**Does a `.pra` made on one system open on another?**
Yes: the streams are the same bytes on every platform (CI checks it on
six), whatever the threads and the SIMD path.

**What does it do with a file it does not know?**
`a` refuses it and says why (`not an image PRA takes (not this format)`);
it is not a general compressor. Inside a file it takes, what it does not
model (a TIFF's LZW strips, a PSD's metadata) goes through as bytes.

**What about a damaged `.pra`?**
`x` and `t` refuse it (the size or the hash does not match, or the stream
does not decode); nothing is written unless `--keep-corrupt`. PRA does not
repair: keep backups, or use an archiver with recovery records.

**Threads?**
`-th N` (default: the processors, up to 8): files at once, and an image's
bands (about 1 MiB each). The output is the same with any number.

**Can PRA read packPNM's files?**
No. PRA is packPNM's spiritual successor, not a new version of it: a new
codec and container, written from scratch.

**Will my `.pra` files open in later releases?**
Not promised yet: the formats are fixed in a 0.9.x release
([doc/STABILITY.md](https://github.com/YadeWira/PRA/blob/master/doc/STABILITY.md)).
Until then a release that cannot read an older `.pra` refuses it; it never
gives back a wrong file.

**Encryption?**
No. The hash catches accidents, not tampering.

**macOS will not open it.**
The binaries are not signed: `xattr -d com.apple.quarantine pra`.

**How do I report a bug?**
`pra report FILE`: see [[Reporting bugs|Reporting-bugs]].

**What license?**
MIT. PRA takes ideas from packPNM (LGPLv3) but none of its code; several
units come from [PJA](https://github.com/YadeWira/PJA), which is MIT too.
