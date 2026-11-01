# Using pra

```
pra a [options] FILE...     compress:  image.ppm -> image.pra
pra x [options] FILE...     extract:   image.pra -> image.ppm
pra list FILE...            what each .pra holds
```

There are no releases yet: build it from source ([[Building]]).

## Examples

```sh
pra a scan.pgm                       # scan.pra next to it
pra a *.ppm -o packed/               # every PPM into packed/
pra x packed/*.pra --output-dir=out  # back, with their own extensions
pra list packed/*.pra                # sizes and BLAKE3 of each
pra x -f image.pra                   # replace image.ppm (only with what verified)
```

## Switches

| switch | what it does |
|---|---|
| `-o PATH` | output name with one input; a directory if it exists or ends in `/` |
| `--output-dir=DIR` | output directory |
| `-f`, `--force` | replace an existing output, only with something that verified |
| `-th N`, `--threads=N` | threads (default: the processors, up to 8): files at once, and what is left to each file's bands. The `.pra` is the same whatever the threads |
| `--max-output=SIZE` | `x`: refuse a declared original above SIZE (`256M` by default; `K`, `M`, `G`; `0` = no limit) |
| `--keep-corrupt` | `x`: an output that does not verify stays as `NAME.corrupt` |
| `-n`, `--dry-run` | do everything but write |
| `-q`, `--quiet` | only errors |
| `--` | the rest are files |

Exit status: 0 when every file went through, 1 when any failed (each with
its line on stderr), 2 for a usage error.

## Good to know

- An image the codec cannot make smaller (noise) is stored as it is: at
  most 52 bytes more than the original, and `a` says `stored as is`.
- `a` refuses what it does not understand, and says why: a plain (ASCII)
  PNM is `unsupported variant` for now.
- The extension comes back as it was written: `scan.PGM` stays `scan.PGM`.
- The same switches as PJA's `pja`, so both behave the same.

Every switch and the reasons behind it:
[doc/CLI.md](https://github.com/YadeWira/PRA/blob/master/doc/CLI.md); the
file format: [doc/FORMAT.md](https://github.com/YadeWira/PRA/blob/master/doc/FORMAT.md).
