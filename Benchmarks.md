# Benchmarks

## Against general-purpose compressors and packPNM

Measured on 15/11/2026 with PRA 0.2.0 (stream versions 3 and
4), on every file under 20 MB of a local corpus of raster formats (the
family's corpus, `image/<format>`: 739 real files, 637.8 MB). Each tool's
whole output against the set's input; every PRA output was extracted and
compared, and so was packPNM's; a file a tool does not take, or that does
not come back byte for byte, counts at its own size. xz `-9e`, zstd `-19
--long=27`, packPNM 1.6d `-np` (only on the formats it takes); PRA `a -th 1`.

| set | files | size | xz -9e | zstd -19 | packPNM 1.6d | PRA |
|---|---|---|---|---|---|---|
| Netpbm (PBM, PGM, PPM, PAM, PFM) | 51 | 52.4 MB | 33.66% | 37.20% | 84.04% | **22.04%** |
| BMP | 42 | 24.7 MB | 27.21% | 30.03% | 61.43% | **16.90%** |
| Radiance HDR | 10 | 29.7 MB | 72.64% | 78.67% | 100.00% | **53.72%** |
| TIFF and BigTIFF | 131 | 162.9 MB | 66.03% | 69.52% | - | **58.30%** |
| PSD | 12 | 30.4 MB | 36.47% | 41.05% | - | **29.08%** |
| film and science (DPX, Cineon, FITS, VICAR, DICOM, OpenEXR) | 58 | 119.4 MB | 37.82% | 41.95% | - | **29.09%** |
| IFF, MIFF, XCF, PICT | 220 | 75.2 MB | 53.49% | 58.89% | - | **45.96%** |
| the rest (TGA, PCX, SGI, Sun, ICO, DDS, XWD, ...) | 216 | 143.0 MB | 42.95% | 48.14% | - | **27.12%** |
| **all** | 740 | 637.8 MB | 48.83% | 53.19% | - | **38.19%** |

PRA is the smallest on every set, about a fifth below xz overall. On TIFF
most of what it does not model is LZW or JPEG data (as bytes); its
Deflate strips are unpacked, their pixels coded and the streams rebuilt
bit for bit (TIFF measured again on 15/11/2026: 61.00% before). packPNM gives back none
of the 10 HDR files (with `-p` it compresses them, but they do not come
back).

Speed: on that corpus, PRA took 2,157 s to compress and 1,468 s to extract
on one thread each (0.30 and 0.43 MB/s). On 20 Netpbm and BMP files both
take (6.8 MB; two Xeon E5-2697A v4; "8 at once": `pra -th 8`, packPNM 8
processes):

| | packPNM 1.6d | PRA |
|---|---|---|
| compress, 1 thread | **1.5 s** | 13.4 s |
| decompress, 1 thread | **1.6 s** | 9.1 s |
| compress, 8 at once | **0.35 s** | 2.7 s |
| decompress, 8 at once | **0.45 s** | 3.2 s |

packPNM is about 9 times faster; PRA's model (for every coded bit: 10 contexts,
two mixers, an APM and the match models) runs the same both ways.

## How it was measured

[tools/bench_sets.py](https://github.com/YadeWira/PRA/blob/master/tools/bench_sets.py)
`<pra> <packPNM> <corpus> <work dir>`: the sets are folders of the corpus,
each file through every tool on its own (32 at once), PRA's and packPNM's
outputs extracted and compared. The speed table: the same 20 files as the
[[safety measurements|Safety-and-robustness]], timed with the wall clock.

## Earlier: against packPNM on its own formats (01/11/2026)

Before 0.1.0 (stream version 1), on the Netpbm, BMP and Radiance HDR files
of the corpus: 92 real files, 136.3 MB.

| | size | packPNM 1.6d | PRA (then) |
|---|---|---|---|
| all 92 files | 136.3 MB | 86.87% | **46.13%** |
| the 61 files both give back | 29.3 MB | 38.85% | **34.47%** |

Some files:

| file | size | packPNM | PRA |
|---|---|---|---|
| abydos.ppm (800x600 RGB) | 1,440,015 | 162,239 | **84,258** |
| sample_1920x1280.ppm | 7,372,817 | 3,007,624 | **2,731,248** |
| lighthouse_rgb48.ppm (16-bit RGB) | 2,359,405 | 1,599,292 | **1,486,239** |
| dragon.pgm (few gray levels) | 64,015 | 23,963 | **11,444** |
| SWAN.BGA (8-bit palette BMP) | 787,226 | 189,350 | **120,672** |
| example.bmp (24-bit) | 2,880,122 | 1,316,779 | **1,184,518** |
| abydos.bmp (32-bit) | 1,920,138 | 173,703 | **90,976** |
| sample_1920x1280.hdr | 8,261,033 | does not come back | **3,834,183** |
| memorial.pfm (float RGB) | 4,718,613 | not taken | **840,233** |

Where PRA lost then: files of a few hundred bytes (its stream's own header)
and one 24-bit BMP flag (588 against 546 bytes). The 0.1.0 release took
the same files to 30.79% (doc/CODEC.md).

## Bands and threads

An image is cut into independent bands of about 1 MiB (since 15/11/2026;
2 MiB before), coded and decoded at once on as many threads (the
processors, up to 8 by default; the `.pra` is the same whatever the
threads). Bands cost 0.17% on the tuning set. Measured both band sizes at
the same moment, default threads: sample_1920x1280.ppm `a` 6.1 -> 3.0 s,
`x` 5.8 -> 2.8 s, +0.22% in size; forest_path.hdr `a` 9.0 -> 7.7 s, +0.27%.

The model's mixer runs in SSE4.1 assembly on x86-64 (with a Pascal twin
everywhere else, giving the same bytes; `--cpu=plain` takes it).

Every step of the tuning, and what was tried and dropped:
[doc/CODEC.md](https://github.com/YadeWira/PRA/blob/master/doc/CODEC.md).
