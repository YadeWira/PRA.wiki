# Benchmarks

Measured on 01/11/2026 (stream version 1), on the Netpbm, BMP and Radiance
HDR files of a local corpus: 92 real files, 136.3 MB. Every output was
decompressed and compared with the original; a file a tool does not take,
or that does not come back byte for byte, counts at its own size.

| | size | packPNM 1.6d | PRA |
|---|---|---|---|
| all 92 files | 136.3 MB | 86.87% | **46.13%** |
| the 61 files both give back | 29.3 MB | 38.85% | **34.47%** |

On the files both give back, PRA's output is 11% smaller. packPNM gives
back none of the HDR files (with `-p` it compresses them, but they do not
come back), and takes no PAM, PFM, OS/2 2.x BMP or 32-bit BMP with
bitfields. Note that packPNM's own `-ver` is not enough: on a PBM with two
images it warns, drops the second one, and the result passes as compressed.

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

Where PRA loses: files of a few hundred bytes (its stream's own header)
and one 24-bit BMP flag (588 against 546 bytes).

Speed (01/11/2026): `pra a` verifies on a second thread while it
compresses, and an image is cut into independent bands of about 1 MiB that
are coded and decoded at once, on as many threads (the processors, up to 8
by default; the `.pra` is the same whatever the threads). Bands cost 0.17%
on the tuning set.

Since 15/11/2026 the bands are 1 MiB (they were 2 MiB, which left a 7 MB
photo in 3 bands, so more threads did not help). Measured both builds at
the same moment, default threads: sample_1920x1280.ppm `a` 6.1 -> 3.0 s,
`x` 5.8 -> 2.8 s, +0.22% in size; forest_path.hdr `a` 9.0 -> 7.7 s, +0.27%.
The table below is from 01/11, with 2 MiB bands.

| file | size | `pra a` | `pra x` |
|---|---|---|---|
| sample_1920x1280.ppm (a noisy photo) | 7.0 MB | 4.4 s | 3.8 s |
| sample_1920x1280.pfm (float RGB) | 28.1 MB | 8.7 s | 7.6 s |
| forest_path.hdr | 10.2 MB | 5.9 s | 5.0 s |
| abydos.ppm (one band) | 1.4 MB | 1.3 s | 1.1 s |

The model's mixer runs in SSE4.1 assembly on x86-64 (with a Pascal twin
everywhere else, giving the same bytes).

Every step of the tuning, and what was tried and dropped:
[doc/CODEC.md](https://github.com/YadeWira/PRA/blob/master/doc/CODEC.md).
