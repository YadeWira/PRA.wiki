# Releases

Newest first. Until a 0.9.x release fixes them, the formats may change
from one release to the next: each row says whether they did
([doc/STABILITY.md](https://github.com/YadeWira/PRA/blob/master/doc/STABILITY.md)).

| version | date | what changed |
|---|---|---|
| [0.3.0](https://github.com/YadeWira/PRA/releases/tag/v0.3.0) | 22/12/2026 | TIFF Deflate strips and tiles unpacked, coded as pixels and rebuilt bit for bit (PPA's deflate layer; building needs a C compiler); 64-bit float TIFF. Fixed: an output that is its own input was replaced with `-f`; now refused. Stream version 5 for files with deflate parts (0.2.0 refuses them); every `.pra` of 0.2.0 opens. |
| [0.2.0](https://github.com/YadeWira/PRA/releases/tag/v0.2.0) | 15/11/2026 | The family's commands: `t`, `info`, `report`, `bench`, `selftest`, `--stats`, `--json`, `--cpu`, `--no-verify`, exit status 3 for a bug; durable writes (flushed before they take their name, cleaned on Ctrl-C, `--clean-temps`, `--no-sync`). FITS of every BITPIX and its extensions, IFF RGBN and RGB8, bare DIBs, BMP and TIFF after MacBinary, BMP cut short, DPX of several elements. Bands of 1 MiB. Formats: the same container and stream versions as 0.1.0; every `.pra` of 0.1.0 opens; some new files make streams 0.1.0 refuses. |
| [0.1.0](https://github.com/YadeWira/PRA/releases/tag/v0.1.0) | 01/11/2026 | The first release: 40-odd raster formats (Netpbm, BMP, HDR, TGA, PCX, SGI, TIFF, PSD, DPX, FITS, DICOM, OpenEXR, IFF, MIFF, XCF, PICT and more), files of several images, PSD composites against their layers. Container version 1, stream versions 3 and 4. |
