# Roadmap

| Layer | Unit | Status |
|---|---|---|
| hash (BLAKE3-128) | `pas/prablake3.pas` | done, from PJA |
| binary arithmetic coder | `pas/praarith.pas` | done, from PJA |
| raster layout and limits | `pas/praraster.pas`, `pas/pralimits.pas` | done |
| Netpbm parser (P4-P7, PF, Pf) | `pas/prapnm.pas` | done |
| model (counters, mixers, APM) | `pas/pramodel.pas` | first version |
| codec stream, version 1 | `pas/pracodec.pas` | first version |
| container (`.pra`) | `pas/praformat.pas`, `pas/prapack.pas`, `pas/prafs.pas` | done |
| command line (`pra`) | `pas/pracli.pas` | done |
| BMP and Radiance HDR parsers | `pas/prabmp.pas`, `pas/prahdr.pas` | done |
| speed, first pass | `pas/pramodel.pas` (SSE4.1), `pas/pracodec.pas` | done: 0.7 to 1.2 MB/s a thread, from 0.3 |
| independent bands, several threads | `pas/pracodec.pas` | done: up to 3.7 MB/s on 8 threads |
| TGA, PCX, SGI, Sun Raster, farbfeld, WBMP | `pas/praother.pas`, `pas/prarle.pas` | done |
| XWD, MTV, VIFF, VIPS, uncompressed DDS | `pas/praother.pas` | done |
| header and tail coded (stream version 2) | `pas/prabytes.pas` | done |
| several images a file: ICO, CUR, DCX, Netpbm, DDS mipmaps (stream version 3) | `pas/praparts.pas` | done |
| BMP RLE8 and RLE4, plain PBM/PGM/PPM | `pas/prarle.pas`, `pas/praplain.pas` | done |
| DPX, Cineon, FITS, VICAR, DICOM, OpenEXR (uncompressed) | `pas/prasci.pas` | done |
| TIFF, PSD, IFF; PackBits; copies of parts | `pas/praparts.pas`, `pas/praother.pas`, `pas/prarle.pas` | done |
| match models (image stream version 4) | `pas/pracodec.pas` | done: photos 6.5% smaller, synthetic images 5.5% |
| MIFF, XCF | `pas/praother.pas`, `pas/praparts.pas`, `pas/prarle.pas` | done |
| PICT | `pas/praparts.pas`, `pas/prarle.pas` | done |
| more | | next: see [[What PRA handles|What-PRA-handles]] |
| zpaq-std plugin with a ZPAQL decoder | | later |

The repository's README keeps the same table up to date.
