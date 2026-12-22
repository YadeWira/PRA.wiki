# PRA

**PRA** (packRaster Algorithm) recompresses raster images without loss:
Netpbm, BMP, Radiance HDR, TIFF, PSD, DPX, FITS, DICOM, OpenEXR and some
forty more formats whose pixels are stored raw or with a simple run-length
code. On a corpus of 638 MB of such files it makes 38.9% of their size
(xz -9e: 48.8%), giving back every file **byte for byte**, verified before
anything is written. It is the spiritual successor of
[packPNM](https://github.com/packjpg/packPNM): written from scratch, with a
codec and container of its own, in FreePascal with some x86-64 assembly and
no libraries.

```sh
pra a image.ppm          # -> image.pra
pra x image.pra          # -> image.ppm, the same file byte for byte
```

The formats are not fixed yet: a 0.9.x release will fix them, and until
then a release refuses a `.pra` it cannot read, never misreads it
([doc/STABILITY.md](https://github.com/YadeWira/PRA/blob/master/doc/STABILITY.md)).

## The family

PRA belongs to a family of recompressors that share that rule: the original
comes back byte for byte, and nothing is written unless it verified.

| Sibling | Formats | Successor of |
|---|---|---|
| [PJA](https://github.com/YadeWira/PJA) | JPEG, JPEG-LS and JPEG 2000 | [packJPG](https://github.com/YadeWira/packJPG) |
| [PMPA](https://github.com/YadeWira/PMPA) | MPEG audio (MP1, MP2, MP3) | [packMP3](https://github.com/YadeWira/packMP3), [packMP2](https://github.com/YadeWira/packMP2) |
| **PRA** | raster images (PNM, BMP, TIFF, PSD, HDR, ...) | [packPNM](https://github.com/packjpg/packPNM) |
| [PPA](https://github.com/YadeWira/PPA) | the PNG family (PNG, APNG, MNG, JNG) | [packPNG](https://github.com/YadeWira/packPNG) |
| [PAIA](https://github.com/YadeWira/PAIA) | animated images (GIF, WebP, FLI/FLC, ANI, ...) | (new) |
| [POA](https://github.com/YadeWira/POA) | Ogg (Vorbis, Opus, FLAC, Speex, Theora) | (new) |
| [PDA](https://github.com/YadeWira/PDA) | documents (PDF, Office, OpenDocument, EPUB, CHM, ...) | (new) |
| [PZA](https://github.com/YadeWira/PZA) | deflate streams: zip, gzip, zlib | packZIP |
| [PEA](https://github.com/YadeWira/PEA) | executables (PE, ELF, Mach-O), UPX-packed or not | (new) |

| Cousin | What it does | Why a cousin |
|---|---|---|
| [PLZO](https://github.com/YadeWira/plzo) | LZO: a compressor (LZO1X) and a recompressor of LZO streams (lzop, kernels and initramfs, squashfs, ...) | a clean-room LZO, byte for byte with LZO 2.10; not a pack* successor |

## Pages

- [[Installing]]: the release archives, checking them, macOS
- [[Using pra|Using-pra]]: every command and switch, exit codes
- [[What PRA handles|What-PRA-handles]]: the formats and variants, what goes as bytes
- [[Benchmarks]]: against xz, zstd and packPNM, sizes and speed
- [[Safety and robustness|Safety-and-robustness]]: damage, kills, links; what PRA does by design
- [[Reporting bugs|Reporting-bugs]]: `pra report`, what it sends and what not
- [[The zpaq-std plugin|The-zpaq-std-plugin]]: planned
- [[Library and 7-Zip|Library-and-7-Zip]]: planned
- [[Platforms]]: the six CI builds, the same bytes on each
- [[Building]]: from source, and the test suites
- [[Source layout|Source-layout]]: for contributors
- [[FreePascal pitfalls|FreePascal-pitfalls]]: the traps met
- [[How it works|How-it-works]]: the design, layer by layer
- [[Releases]]: what changed in each
- [[FAQ]]

The repository's documents are the reference:
[CLI.md](https://github.com/YadeWira/PRA/blob/master/doc/CLI.md) (the command),
[CODEC.md](https://github.com/YadeWira/PRA/blob/master/doc/CODEC.md) (the codec, with its measurements),
[FORMAT.md](https://github.com/YadeWira/PRA/blob/master/doc/FORMAT.md) (the `.pra` file),
[FORMATS.md](https://github.com/YadeWira/PRA/blob/master/doc/FORMATS.md) (the formats, taken and planned),
[STABILITY.md](https://github.com/YadeWira/PRA/blob/master/doc/STABILITY.md) and
[POLICY.md](https://github.com/YadeWira/PRA/blob/master/doc/POLICY.md) (the limits).
