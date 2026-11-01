# FAQ

**Can PRA read `.ppn` files from packPNM?**
No. PRA is packPNM's spiritual successor, not a new version of it: a new
codec and container, written from scratch.

**Why not just use PNG or a general-purpose compressor?**
PRA keeps the original file byte for byte (header, comments, padding,
whatever follows the image) while modelling the pixels as an image, which a
general-purpose compressor does not do.

**Why does PRA reject my P1/P2/P3 file?**
The plain (ASCII) variants are not handled yet: their formatting (spaces,
line breaks) would have to be modelled to give the file back exactly.

**What license?**
MIT. PRA takes ideas from packPNM (LGPLv3) but none of its code. Two units
(the BLAKE3 hash and the arithmetic coder) come from
[PJA](https://github.com/YadeWira/PJA), which is MIT too.
