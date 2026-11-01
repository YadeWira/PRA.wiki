# PRA

**PRA** (packRaster Algorithm) recompresses raster images without loss:
files whose pixels are stored raw or with a simple RLE (PNM, PAM, PFM, BMP,
Radiance HDR, TGA, PCX and more), giving back the original **byte for
byte**. It is written in FreePascal, with C and x86-64 assembly only where a
measurement says they pay, and no libraries.

PRA is the **spiritual successor** of
[packPNM](https://github.com/YadeWira/packRAW): written from scratch, with a
codec and container of its own. It shares no code with packPNM and does not
read its files.

```sh
pra a image.ppm          # -> image.pra
pra x image.pra          # -> image.ppm, the same file byte for byte
pra list image.pra       # original size, stored size, hash
```

Nothing is written under an output's name unless it verified: `a`
decompresses its own result and compares it with the input first, and `x`
checks the size and the BLAKE3 hash the `.pra` carries.

> **Status: in development (0.1.0, no release yet).** Binary PBM, PGM, PPM,
> PAM and PFM, BMP, Radiance HDR, TGA, PCX, SGI, Sun Raster, farbfeld,
> WBMP, XWD, MTV, VIFF, VIPS, uncompressed DDS, ICO, CUR, DCX, DPX,
> Cineon, FITS, VICAR, DICOM, uncompressed OpenEXR, TIFF, PSD and IFF
> work today: see
> [[Roadmap]].

## Pages

- [[Using pra|Using-pra]]: commands, switches, examples
- [[What PRA handles|What-PRA-handles]]: the target formats and what works today
- [[How it works|How-it-works]]: the design, layer by layer
- [[Roadmap]]: what is done and what comes next
- [[Building]]: from source, and running the tests
- [[Source layout|Source-layout]]: for contributors
- [[Benchmarks]]: against packPNM
- [[FAQ]]

The repository's documents go deeper: [FORMATS.md](https://github.com/YadeWira/PRA/blob/master/doc/FORMATS.md)
(the target formats, with the sample corpus) and
[POLICY.md](https://github.com/YadeWira/PRA/blob/master/doc/POLICY.md) (the limits and why).
