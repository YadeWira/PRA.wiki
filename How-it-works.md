# How it works

PRA is built in layers, from the bottom up, and each layer has its own
tests before the next one starts.

## 1. Header, pixels, tail

A parser does not convert an image: it finds where the pixels are and
describes how they are laid out (width, height, samples a pixel, bits a
sample, byte order, row size). The file is then three consecutive parts:

```
header  [0, dataOffset)                       its bytes, coded by a byte model
pixels  [dataOffset, dataOffset + dataLength) modelled by the codec
tail    [dataOffset + dataLength, end)        its bytes, coded by a byte model
```

Rebuilding the file is joining the three again. So a parser can be wrong
about a file without losing a byte: the worst it can do is make compression
worse. That is why the parsers are liberal (a sample above PGM's maxval is
fine, and anything after the image is the tail) and strict only about one
thing: the pixels have to be in the file.

The header and the tail are not images, but they are not random either:
fields of 2 and 4 bytes, names, palettes. A small model of their own
(`prabytes`) codes them, or they are kept as they are when that is not
smaller. On the test corpus that takes them from 205 KB to 37 KB, a fifth
less than xz on each; it matters most for small files, where the header
can be a third of the file.

A file of several images (an icon of several sizes, a DCX fax, a DDS
texture's mipmaps) is cut into parts: images and bytes between them. Each
image is coded as if it were a file of its own, and the file is the parts
joined again. A part that is not an image PRA can code is kept as bytes,
so such a file never fails as a whole.

## 2. Limits before anything

The limits (image sides, samples a pixel, header size) live in one unit, and
the same function checks them when writing and when reading. Sizes are
checked by division before anything is multiplied, so a hostile header
cannot overflow them.

## 3. The codec

Each sample is predicted from its neighbours: for red and blue, by the
median predictor on their difference to green; for gray and green, by 12
predictors blended by how well each did around the pixel. The residual is
coded bit by bit (its length, its bits, its sign) through 10 contexts mixed
by two mixers and refined by an APM, into a binary arithmetic coder.
Two match models add what the last time the same 2 (and 4) samples came
in a row predicts for the next one: images repeat themselves more than
one would think, photos too (6.5% smaller with them).
1-bit images have their own model of neighbouring pixels (with two match
models of their own); 32-bit samples (floats, integers) are coded as two
16-bit halves and 64-bit ones (FITS's integers and doubles) as four
quarters, each after the one above it. A PSD's composite is coded with its
layers' pixels as a third prediction. An image is cut into bands of about
1 MiB, each with fresh models, so that bands are coded and decoded on
several threads. An image of one channel of up to 8 bits is
coded twice, as intensities and as symbols (each value whole, in contexts
of the exact neighbouring values), and the smaller is kept: that is what
palette BMPs and drawings need. A Radiance HDR file's run-length lines are
decoded, and each line's coder is recorded so the lines can be written
again byte for byte. The details and every measurement:
[doc/CODEC.md](https://github.com/YadeWira/PRA/blob/master/doc/CODEC.md).

The model works in **32-bit integers only, with no floating point**, so
that:

- every platform (x86, x86-64, ARM64; Linux, macOS, Windows) produces the
  same bytes, which the CI checks;
- a ZPAQL decoder can reproduce it, for a future
  [zpaq-std](https://github.com/YadeWira/zpaq-std) plugin.

## 4. Run-length files, whoever wrote them

A run-length coded file (TGA, PCX, SGI, Sun Raster) is its pixels plus the
choices of the program that wrote it: where each packet starts, whether it
is a run or a literal, how long it is. Given both, the file's bytes follow.
So PRA decodes the pixels and gives them to the pixel coder like any
others, and codes the choices on their own, in contexts of what a usual
coder would have done at that point. A writer that follows the usual rule
costs a fraction of a bit a packet; one that does not costs a little more,
and still comes back byte for byte. Nothing has to be recognised: there is
no list of known programs to fall off.

## 5. Verified before written

Compressing decompresses the result and compares it with the input before
anything is written (each band decoded on a thread of its own while it is
coded); if it does not come back the same, the file is refused. The
container carries the original's size and BLAKE3-128 hash, so damage after
writing is caught on extraction; the output takes its name only once it is
whole and on the disk ([[Safety and robustness|Safety-and-robustness]]).
