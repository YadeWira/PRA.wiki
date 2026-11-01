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

> **Status: in development.** The codec works and verifies itself; the
> `.pra` container and the `pra` command come next: see [[Roadmap]].

## Pages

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
