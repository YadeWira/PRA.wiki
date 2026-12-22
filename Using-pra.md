# Using pra

```
pra a [options] FILE...     compress:  image.ppm -> image.pra
pra x [options] FILE...     extract:   image.pra -> image.ppm
pra list FILE...            what each .pra holds
pra t FILE...               test each .pra: extract and verify, write nothing
pra info FILE...            the structure of each file, and what PRA does with it
pra report [FILE]           a bug report, and a link to open an issue with it
pra bench FILE...           how fast this machine compresses and extracts them
pra selftest                the samples inside the binary, on every SIMD path
pra --version               the build, the system and the SIMD path
```

The same command and switches as the family's others (PJA's `pja`).

## Examples

```sh
pra a scan.pgm                       # scan.pra next to it
pra a *.tif -o packed/               # every TIFF into packed/
pra x packed/*.pra --output-dir=out  # back, with their own extensions
pra list packed/*.pra                # sizes and BLAKE3 of each
pra t packed/*.pra                   # check them, write nothing
pra x -f image.pra                   # replace image.ppm (only with what verified)
pra info photo.psd                   # its layers and composite, and what a does
pra a --json *.ppm > log.jsonl       # a JSON object a file, then a summary
```

## Switches

| switch | what it does |
|---|---|
| `-o PATH` | output name with one input; a directory if it exists or ends in `/` |
| `--output-dir=DIR` | output directory |
| `-f`, `--force` | replace an existing output, only with something that verified |
| `-th N`, `--threads=N` | threads (default: the processors, up to 8): files at once, the largest first, and what is left to each file's bands. The `.pra` is the same whatever the threads |
| `--max-output=SIZE` | `x`: refuse a declared original above SIZE (`256M` by default; `K`, `M`, `G`; `0` = no limit) |
| `--keep-corrupt` | `x`: an output that does not verify stays as `NAME.corrupt` |
| `--no-verify` | `a`: do not decode the stream to check it before writing |
| `--no-sync` | do not wait for each output to reach the disk |
| `--clean-temps` | delete the temporaries an interrupted run left |
| `-n`, `--dry-run` | do everything but write |
| `-q`, `--quiet` | only errors |
| `--stats` | `a`, `x`, `t`: where each file's time went |
| `--json` | `a`, `x`, `t`, `info`, `list`: one JSON object a file, then a summary |
| `--cpu=PATH` | the SIMD path: `plain` or `sse41` (the same output) |
| `--` | the rest are files |

## Exit status

| code | meaning |
|---|---|
| 0 | every file went through |
| 1 | a file failed (each with its line on stderr) |
| 2 | usage error |
| 3 | a bug in PRA: `pra report FILE`, see [[Reporting bugs|Reporting-bugs]] |
| 130, 143, 129, 141 | ended by SIGINT, SIGTERM, SIGHUP or SIGPIPE, its temporaries deleted |

## Good to know

- An output is never written over without `-f`, and then only with
  something that verified. A run cut short never leaves a partial file
  under the output's name.
- From the release after 0.2.0, an output that is its own input (or, on
  Unix, a link to it) is refused even with `-f`. In 0.1.0 and 0.2.0,
  `pra a -f x.ppm -o x.ppm` replaces the image with its `.pra` (`pra x`
  gives it back): do not name the input as the output.
- An image the codec cannot make smaller (noise) is stored as it is: at
  most 52 bytes more than the original, and `a` says `stored as is`.
- `a` refuses what it does not understand, and says why
  (`not an image PRA takes (unsupported variant)`).
- The extension comes back as it was written: `scan.PGM` stays `scan.PGM`.

Every switch and the reasons behind it:
[doc/CLI.md](https://github.com/YadeWira/PRA/blob/master/doc/CLI.md); the
file format: [doc/FORMAT.md](https://github.com/YadeWira/PRA/blob/master/doc/FORMAT.md).
