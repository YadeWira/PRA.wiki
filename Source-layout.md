# Source layout

| file or folder | what it does |
|---|---|
| `pas/pra.inc` | the options every unit includes (`$R+`, `$Q+` mandatory) |
| `pas/prablake3.pas` | BLAKE3-128 (from PJA) |
| `pas/praarith.pas` | the binary arithmetic coder, and the stream a verifier reads while it is written (from PJA) |
| `pas/pramodel.pas` | counters, mixers (SSE4.1 assembly and a Pascal twin), APM |
| `pas/pracodec.pas` | the pixel model, the codec stream (versions 3, 4 and 5), bands, Deflate parts, the verification beside the coding |
| `pas/prabytes.pas` | the model of a header's and a tail's bytes |
| `pas/praraster.pas`, `pas/pralimits.pas` | the layout a parser reports; every limit in one place |
| `pas/prapnm.pas`, `pas/praplain.pas` | Netpbm, binary and plain text |
| `pas/prabmp.pas`, `pas/prahdr.pas` | BMP; Radiance HDR |
| `pas/praother.pas` | TGA, Sun, PCX, SGI, farbfeld, WBMP, XWD, MTV, VIFF, VIPS, DDS, IFF, MIFF |
| `pas/prasci.pas` | DPX, Cineon, FITS, VICAR, DICOM, OpenEXR |
| `pas/prarle.pas` | every run-length coding and PackBits, rebuilt byte for byte from the pixels and the choices |
| `pas/praparts.pas` | files of several images: TIFF, PSD, XCF, PICT, ICO, CUR, DCX, DDS mipmaps, Netpbm in a row |
| `pas/praformat.pas`, `pas/prapack.pas` | the `.pra` container; original to `.pra` and back |
| `pas/prafs.pas` | writing a file: no links followed, a temporary flushed before it takes its name, cleaned on signals (from PJA) |
| `pas/pracli.pas` | the `pra` command (from PJA's) |
| `pas/prainfo.pas`, `pas/prainforaster.pas` | `info` and `report`'s description of a file: the tree, JSON; the raster and `.pra` providers |
| `pas/prareport.pas`, `pas/prabench.pas`, `pas/praselftest.pas` (+ `.inc`) | `report`, `bench`, `selftest` (from PJA's) |
| `pas/prasysinfo.pas`, `pas/pracpu.pas`, `pas/prastage.pas`, `pas/prathread.pas`, `pas/praconsole.pas` | the build and the machine, `--cpu`; processors; `--stats`'s stages; joining threads; UTF-8 on Windows consoles (from PJA) |
| `pas/collisions.py` | finds identifiers that clash case-insensitively |
| `pas/run_tests.sh`, `pas/tests/` | the suite: one `test_*.pas` per layer, `cli.sh`, `fuzz_decode` |
| `vendor/ppa/` | PPA's deflate layer, copied as it is from PPA 0.3.0's release (`SHA256SUMS`): a deflate stream into its bytes and a recipe, and back bit for bit |
| `scripts/build_c.sh` | builds that layer's C part |
| `tests/` | small synthetic samples (`scripts/mksamples.py`; never real-world files) |
| `tools/gen_selftest.py` | writes `pas/praselftest.inc` |
| `scripts/` | the samples' generator; a 32-bit FreePascal for Linux |
| `doc/` | CLI.md, CODEC.md, FORMAT.md, FORMATS.md, POLICY.md, STABILITY.md |
| `.github/` | CI (`test.sh` on six platforms), the release workflow, the issue form |

## Rules

- **Range and overflow checks are on** in every unit; a unit does not
  compile without them. A `-dPRA_FAST` build may turn them off in the model
  and the coders only, never in the parsers. Validation works on arrays,
  not pointers: `$R+` does not check pointer accesses.
- **Assembly only where a measurement says it pays**, each routine with a
  Pascal twin and a test holding both to the same streams.
- **No floating point in the model**: the same bytes on every platform.
- Code, comments, documents and commits in English.
