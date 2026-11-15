# Reporting bugs

PRA checks everything it writes, so a bug usually shows as a refusal of a
file it should take, a `.pra` that does not extract, or a run that ends
with **"This is a bug in PRA"** (exit status 3). Any of those is worth an
issue. This page says how to make one that can be acted on, and what it
does and does not send.

## The short way

```sh
pra report scan.tif -o report.txt
```

That writes a plain-text report and prints a link. Open the link: it is a
[new issue](https://github.com/YadeWira/PRA/issues/new?template=bug_report.yml)
with the report already pasted in. Add the command you ran, what it printed
and what you expected, and submit. A report too long for a link keeps its
start and its end, with a line in place of the rest (`pra report` says so
before the link): paste the whole `report.txt` into the issue as well.

No file to blame? `pra report` alone gives the part about PRA and the
machine.

## What a report contains

- **PRA**: version, the commit it was built from, the build date, the
  FreePascal version, the target.
- **The machine**: the system and its version, the processor's name, the
  SIMD features PRA uses (SSE4.1), the path it runs (`plain`, `sse41`), how
  many processors, how many threads.
- **The command line**, with every path cut to the file's name.
- **The file**: its size and BLAKE3-128 hash, what PRA does with it
  (`takes it: stream version 4, ...`, `refuses it: NotRaster(...)`), and its
  structure: the format, each image's layout (size, channels, bits, byte
  order, where the pixels are, how they are coded), the parts of a file of
  several images; for a `.pra`, the container and the stream inside.

## What it does not contain

- **No image**: not a pixel.
- **No header contents**: comments, XML, ICC profiles, layer names and
  the like are counted in bytes and nothing else (`header_bytes`,
  `tail_bytes`, the bytes between a file's images).
- **No folders**: your user name or directory layout never appears.

Read the report before sending it: it is plain text.

## Sharing the file

Most bugs need the file itself, but only you decide that:

```sh
pra report --with-file scan.tif -o report.txt
```

puts a copy of the file beside the report as `pra-report-scan.tif`, ready
to attach. GitHub takes `.png`, `.jpg` and `.gif` files as they are; zip
anything else first. If the file is private, say so in the issue: the
structure in the report is often enough, and a maintainer may ask for a
file that shows the same problem.

## Before reporting

- `pra selftest` compresses and extracts the samples built into the binary
  on every SIMD path the machine has (`pra selftest --cpu=plain`: that path
  alone). If it fails, that alone is the bug: report it with `pra report`.
- `pra --cpu=plain a scan.tif` takes the plain path. A problem that goes
  away with it, and not with `--cpu=sse41`, narrows things down a lot: say
  which.
- `pra info scan.tif` shows what the report will say about the file.
- `pra t *.pra` checks `.pra` files without writing anything.

## Exit codes

| code | meaning |
|---|---|
| 0 | everything went through |
| 1 | a file failed (not taken, damaged, unreadable, unwritable) |
| 2 | the command line was wrong |
| 3 | **a bug in PRA**: please report it |
| 130, 143, 129, 141 | ended by SIGINT, SIGTERM, SIGHUP or SIGPIPE (its temporaries deleted) |

## Speed problems

`pra bench scan.tif` times compressing (with and without the verification)
and extracting, with where the time goes, and prints the machine's
details: paste it into the issue. `--stats` on `a`, `x` or `t` gives the
same breakdown for a real run.
