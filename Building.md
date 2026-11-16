# Building

You need **Free Pascal 3.2**, a **C compiler** (gcc or clang; MinGW-w64's
gcc on Windows) and **python3** (source checks and the selftest's
include). No libraries: PRA is Pascal with some x86-64 assembly, and links
PPA's deflate layer (`vendor/ppa`, partly C, copied as it is from PPA
0.3.0) to rebuild Deflate streams bit for bit.

```sh
git clone https://github.com/YadeWira/PRA
cd PRA
./run_tests.sh                       # builds and tests everything
# just the command: the C part, then the Pascal
sh scripts/build_c.sh build/c        # CC=... for another compiler ("gcc -m32", a MinGW one)
fpc -O3 -dPRA_FAST -dPPA_FAST -Fupas -Fipas -Fuvendor/ppa/pas -Fivendor/ppa/pas -Fobuild/c \
    -FUbuild -obuild/pra pas/pracli.pas
```

`PRA_COMMIT=$(git rev-parse --short HEAD)` before `fpc` puts the commit in
`pra --version` and `pra report`.

## The test suites

- **`run_tests.sh`** (Linux): every layer's test built with range and
  overflow checks on (BLAKE3, the arithmetic coder, the model, the parsers,
  the codec, the container, the file writes), a short fuzz run of the
  decoder, the command from the outside (`pas/tests/cli.sh`, 101 cells:
  round trips, links, damage, signals held at the write's fsync with
  strace, every command and switch), the selftest's include checked, and
  the fast build and the Pascal mixer held to the same streams. Each test
  demands a minimum number of passing checks, so a test that silently runs
  nothing is a failure.
- **`.github/test.sh`** (every platform in CI): the layer tests, the
  command, `pra selftest`, every sample compressed and extracted, and the
  SHA-256 of every `.pra` it wrote. A last CI job checks that all six
  platforms wrote the very same bytes.

## Notes

- On Windows, use the scripts from Git Bash or MSYS2 with a native `fpc` on
  the PATH; the scripts use relative paths because a native `fpc` does not
  understand MSYS paths like `/c/...`.
- For a 32-bit Linux build, `scripts/fpc-i386.sh` installs a 32-bit Free
  Pascal from Debian's packages; run with `FPC=/tmp/fpc-i386/fpc`. Run the
  32-bit tests before pushing: `Int64` is not ordinal there
  ([[FreePascal pitfalls|FreePascal-pitfalls]]).
- `tools/gen_selftest.py <pra>` writes `pas/praselftest.inc` again when a
  change makes other streams (the suite says when it is not current).
