# What PRA handles

PRA takes raster images whose pixels can be decoded and rebuilt exactly:
stored raw, or with a simple run-length code. Formats that already carry
strong entropy coding (PNG, GIF, JPEG, WebP, AVIF, QOI) are not its job.

Files are recognised by their **content**, never by their extension.

## Today

| Format | Variants | Parser |
|---|---|---|
| PBM | P4 (binary), rows padded to a byte | done |
| PGM | P5, 8 and 16 bits | done |
| PPM | P6, 8 and 16 bits | done |
| PAM | P7, any DEPTH up to 256, 8 and 16 bits | done |
| PFM | PF (RGB) and Pf (gray), both byte orders | done |

Not yet: the plain (ASCII) P1, P2 and P3, and several Netpbm images in one
file (the second one is kept as bytes for now).

"Parser done" means PRA finds the pixels and their layout. The codec that
compresses them comes next ([[Roadmap]]).

## Planned

1. **Base:** BMP (raw, RLE4, RLE8) and Radiance HDR (RGBE with its RLE).
2. **Header + raw/RLE pixels:** TGA, PCX/DCX, SGI, Sun Raster, ICO/CUR,
   WBMP, XWD, MTV, VIFF, VIPS, uncompressed DDS.
3. **Film and science:** DPX, Cineon, FITS, VICAR, uncompressed DICOM,
   OpenEXR (uncompressed and RLE first).
4. **Containers:** TIFF/BigTIFF (raw, PackBits), PSD, IFF ILBM, and others.

The full list, with the number of samples of each in the test corpus:
[doc/FORMATS.md](https://github.com/YadeWira/PRA/blob/master/doc/FORMATS.md).
