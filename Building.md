# Building

You need **Free Pascal 3.2.2** and **python3** (for a source check). No
libraries.

```sh
git clone https://github.com/YadeWira/PRA
cd PRA
./run_tests.sh
```

Just the command:

```sh
mkdir -p build
fpc -O3 -dPRA_FAST -Fupas -Fipas -FUbuild -obuild/pra pas/pracli.pas
```

`run_tests.sh` builds every test with range and overflow checks on and runs
them; each test demands a minimum number of passing checks, so a test that
silently runs nothing is a failure.

The CI runs `.github/test.sh` on Linux (x86-64, x86, ARM64), macOS (ARM64)
and Windows (x86-64, x86): the layer tests, the `pra` command, every sample
compressed and extracted, and the SHA-256 of every `.pra` it wrote. A last
job checks that all six platforms wrote the very same bytes.

## Notes

- On Windows, use the scripts from Git Bash or MSYS2 with a native `fpc` on
  the PATH; the scripts use relative paths because a native `fpc` does not
  understand MSYS paths like `/c/...`.
- For a 32-bit Linux build, `scripts/fpc-i386.sh` installs a 32-bit Free
  Pascal from Debian's packages; run with `FPC=/tmp/fpc-i386/fpc`.
