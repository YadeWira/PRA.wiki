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
| speed | | next: about 0.3 MB/s today |
| more formats | | see [[What PRA handles|What-PRA-handles]] |
| zpaq-std plugin with a ZPAQL decoder | | later |

The repository's README keeps the same table up to date.
