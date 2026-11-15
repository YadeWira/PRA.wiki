# Releases

Newest first. Until a 0.9.x release fixes them, the formats may change
from one release to the next: each row says whether they did
([doc/STABILITY.md](https://github.com/YadeWira/PRA/blob/master/doc/STABILITY.md)).

| version | date | what changed |
|---|---|---|
| next | | The family's commands: `t`, `info`, `report`, `bench`, `selftest`, `--stats`, `--json`, `--cpu`, `--no-verify`, exit status 3 for a bug; durable writes (flushed before they take their name, cleaned on Ctrl-C, `--clean-temps`, `--no-sync`). IFF RGBN and RGB8. Bands of 1 MiB (twice the threads on a photo). Formats: the same container and streams as 0.1.0 (a `.pra` of 0.1.0 opens). |
| [0.1.0](https://github.com/YadeWira/PRA/releases/tag/v0.1.0) | 01/11/2026 | The first release: 40-odd raster formats (Netpbm, BMP, HDR, TGA, PCX, SGI, TIFF, PSD, DPX, FITS, DICOM, OpenEXR, IFF, MIFF, XCF, PICT and more), files of several images, PSD composites against their layers. Container version 1, stream versions 3 and 4. |
