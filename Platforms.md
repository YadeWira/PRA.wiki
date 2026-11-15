# Platforms

| OS | Architectures | State |
|---|---|---|
| Linux | x86-64 | built and tested in CI, the full suite included; developed here |
| Linux | AArch64 | built and tested in CI; streams byte-identical to x86-64 |
| Linux | x86 (32-bit) | built and tested in CI; streams byte-identical to x86-64 |
| macOS | arm64 (Apple silicon) | built and tested in CI; streams byte-identical to x86-64 |
| Windows | x86-64 | built and tested in CI |
| Windows | x86 | built and tested in CI |

On every platform CI builds the command, runs `pra selftest`, takes every
sample of the repository through `pra a` and `pra x`, and compares the
SHA-256 of the `.pra` files across all six (`.github/test.sh`): a `.pra`
made on one decodes on any other. The x86-64 builds use PRA's SSE4.1
mixer, the others its Pascal version, which the suite holds to the same
streams (and `selftest` checks on every path the processor has).

Every [release](https://github.com/YadeWira/PRA/releases/latest) carries,
for each of the six, the command (`pra-VERSION-PLATFORM`), built and
checked by CI on that platform (`.github/workflows/release.yml`), with
`SHA256SUMS`. The Linux builds need glibc 2.34 or later. The macOS ones are
not signed: after unpacking, `xattr -d com.apple.quarantine pra` lets
Gatekeeper run it.
