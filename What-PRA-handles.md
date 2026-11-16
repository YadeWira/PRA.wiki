# What PRA handles

PRA takes raster images whose pixels can be decoded and rebuilt exactly:
stored raw, or with a simple run-length code. Formats that already carry
strong entropy coding (PNG, GIF, JPEG, WebP, AVIF, QOI) are not its job.

Files are recognised by their **content**, never by their extension.

## Modeled

The pixels go through PRA's image model; everything around them (headers,
palettes, tails, the bytes between a file's images) through its byte
model. Versions: 0.1.0 unless said.

| Format | Variants | |
|---|---|---|
| PBM | P4 (binary), rows padded to a byte; P1 (text) | done |
| PGM | P5, 8 and 16 bits; P2 (text) | done |
| PPM | P6, 8 and 16 bits; P3 (text) | done |
| PAM | P7, any DEPTH up to 256, 8 and 16 bits | done |
| PFM | PF (RGB) and Pf (gray), both byte orders | done |
| BMP | uncompressed, bitfields, RLE8 and RLE4; 1, 2, 4, 8, 16, 24 and 32 bits; Windows 3 to 5 and OS/2 headers; bottom-up and top-down | done |
| Radiance HDR | RGBE and XYZE; flat lines, and run-length lines written by Radiance or by stb_image_write | done |
| TGA | colour-mapped, true colour (16, 24, 32 bits) and grey; raw and run-length | done |
| PCX | 1, 2, 4, 8 bits; 8-bit RGB/RGBA planes; EGA's 1-bit planes; with its palette | done |
| SGI (.sgi, .rgb, .bw) | 1 to 4 channels, 8 and 16 bits; verbatim and run-length | done |
| Sun Raster | 1, 8, 24, 32 bits; raw and run-length | done |
| farbfeld | RGBA, 16 bits | done |
| WBMP | type 0 | done |
| XWD (.xwd) | 1, 4, 8, 16, 24, 32 bits; either byte order; padded rows | done |
| MTV | RGB, 8 bits | done |
| VIFF (.viff, .xv) | one image; bits, bytes, 16 bits, one band of floats; bands as planes | done |
| VIPS (.v) | uncoded, 8 and 16 bits and floats; the XML after the pixels kept | done |
| DDS | uncompressed: 8 to 32 bits, the wide Direct3D formats, volumes, mipmaps, cube maps | done |
| ICO, CUR | DIB entries (colours and AND mask), PNG entries kept as bytes | done |
| DCX | several PCX | done |
| DPX | 8, 10 (packed three to a word), 12, 16 bits, floats; one image element | done |
| Cineon | 8 bits, 10 bits packed | done |
| FITS | 8, 16 bits, floats; three planes | done |
| VICAR | BYTE, HALF, REAL; bands in planes or interleaved | done |
| DICOM | uncompressed: implicit and explicit VR, 8 and 16 bits, gray and RGB, frames | done |
| OpenEXR | one part, scanlines, uncompressed; half or float | done (RLE, ZIP, PIZ, tiles not yet) |
| TIFF, BigTIFF | strips and tiles, uncompressed, PackBits or Deflate (with the horizontal predictor too); every page | done (LZW, JPEG kept as bytes) |
| PSD, PSB | the composite and each layer's channels and mask, raw or RLE | done (ZIP not yet) |
| IFF | ILBM (1-8, 24, 32 planes), PBM, ACBM; ByteRun1; RGBN, RGB8 (Impulse's runs) | done (mask planes not yet) |
| MIFF | PseudoClass and DirectClass, 8 and 16 bits, ImageMagick's RLE | done (Zip, BZip not yet) |
| XCF | GIMP versions 0-3, RLE tiles: layers, masks, channels | done |
| PICT | versions 1 and 2, MacBinary; bitmaps, indices, 16 and 32 bits, PackBits rows; QuickTime raw | done (JPEG QuickTime kept as bytes) |

Several Netpbm images in one file are each coded as an image.

Not yet released: Deflate inside TIFF; TIFF's 64-bit floats.

Since 0.2.0: IFF RGBN and RGB8; FITS of 32 and 64 bits and its extensions; bare DIBs, BMP cut short; BMP and TIFF after MacBinary; DPX of several elements.

## As bytes

Inside a file PRA takes, what it does not model goes through its byte
model, given back as it was: a TIFF's LZW, JPEG and CCITT strips;
a PSD's ZIP channels; a MIFF's Zip or BZip pixels; a QuickTime JPEG inside
a PICT; an ICO's PNG entries. A TIFF's Deflate strips are unpacked (PPA's
deflate layer rebuilds each stream bit for bit from its bytes and a
recipe of a few bytes) and their pixels coded; when the samples are of a
kind PRA does not code, their unpacked bytes go through the byte model.

Refused (`a` says why): Windows 1.0 icons and cursors, OS/2's own icon
format; BMP with JPEG or PNG inside; HDR in other orientations or written
by other run-length coders; DDS compressed with DXT/BC (its blocks are not
pixels); and anything that is not one of the formats above (PNG, GIF,
JPEG, WebP... are the family's other projects').

Plain Netpbm files come back with their writer's formatting (line
lengths, padding, comments), whoever wrote them.

Run-length coded files (TGA, PCX, SGI, Sun Raster, BMP) come back byte for byte
whatever program wrote them: PRA keeps the writer's choices, not a guess of
which program it was. See [[How it works|How-it-works]].

Palette images (BMP of 1 to 8 bits) and gray images of a few levels are
coded either as predicted intensities or as symbols, whichever is smaller:
see [[How it works|How-it-works]].

## Every case is checked

`a` takes a file only if it comes back: each run-length or PackBits coding
is rebuilt from the pixels and the writer's choices and compared, the
stream is decoded and compared with the input, and only then is the `.pra`
written. A file a parser misreads costs compression, never a byte: the
worst case is the file coded as bytes, or refused. The repository's 122
synthetic samples (every layout and coding above) and the local corpus
(about 500 real files of every format, 464 MB) are taken through it at
every change.

## Planned

- FITS of 32 and 64-bit integers and doubles, OpenEXR tiles and deep
  images, DPX of several image elements (samples asked for, 15/11/2026).
- Deflate inside PSD, MIFF and OpenEXR (ZIP), with PPA's deflate layer
  (TIFF's is done).
- The zpaq-std plugin.

The full list, with the number of samples of each in the test corpus:
[doc/FORMATS.md](https://github.com/YadeWira/PRA/blob/master/doc/FORMATS.md).
