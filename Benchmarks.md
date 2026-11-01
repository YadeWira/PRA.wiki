# Benchmarks

Measured on 01/11/2026 with the first version of the codec (stream version
1), on the local corpus of Netpbm files: 51 real files, 81.9 MB. Every file
was compressed and decompressed, and compared with the original. A file a
tool does not take counts at its own size.

| | size | packPNM 1.6d | PRA |
|---|---|---|---|
| all 51 files | 81.9 MB | 89.78% | **46.72%** |
| the 31 files both take | 15.5 MB | 45.85% | **41.81%** |

On the files both take, PRA's output is 8.8% smaller. packPNM takes no PAM
and no PFM; neither takes the plain (ASCII) P1, P2 and P3 files yet.

Some files:

| file | size | packPNM | PRA |
|---|---|---|---|
| abydos.ppm (800x600 RGB) | 1,440,015 | 162,239 | **84,258** |
| sample_1920x1280.ppm | 7,372,817 | 3,007,624 | **2,731,248** |
| lighthouse_rgb48.ppm (16-bit RGB) | 2,359,405 | 1,599,292 | **1,486,239** |
| sample_1920x1280.pgm | 2,457,617 | 1,706,407 | **1,624,986** |
| sample_1920x1280.pbm | 307,213 | 134,008 | **127,969** |
| dragon.pgm (few gray levels) | 64,015 | **23,963** | 27,150 |
| abydos.pam (RGBA) | 1,920,069 | not taken | **91,432** |
| memorial.pfm (float RGB) | 4,718,613 | not taken | **840,233** |

Where PRA loses (images of few gray levels, 15-byte files) is written down
in [doc/CODEC.md](https://github.com/YadeWira/PRA/blob/master/doc/CODEC.md),
with every step of the tuning.
