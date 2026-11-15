# Installing

Every [release](https://github.com/YadeWira/PRA/releases/latest) carries
the `pra` command for six platforms, each built and tested by CI on that
platform:

| platform | archive | notes |
|---|---|---|
| Linux x86-64 | `pra-VERSION-linux-x86_64.tar.gz` | glibc 2.34 or later |
| Linux x86 (32-bit) | `pra-VERSION-linux-x86.tar.gz` | glibc 2.34 or later |
| Linux arm64 | `pra-VERSION-linux-arm64.tar.gz` | glibc 2.34 or later |
| macOS arm64 (Apple silicon) | `pra-VERSION-macos-arm64.tar.gz` | not signed, see below |
| Windows x64 | `pra-VERSION-windows-x64.zip` | |
| Windows x86 (32-bit) | `pra-VERSION-windows-x86.zip` | |

Each archive holds `pra` (`pra.exe` on Windows), the README, the license,
NOTICE, the command's manual (`CLI.md`) and the list of formats
(`FORMATS.md`). Unpack it and put `pra` somewhere on your `PATH`; there is
nothing else to install. `pra selftest` then checks the binary on this
processor (from the release after 0.1.0).

There is no zpaq-std plugin nor 7-Zip codec yet
([[The zpaq-std plugin|The-zpaq-std-plugin]], [[Library and 7-Zip|Library-and-7-Zip]]).

## Checking the download

`SHA256SUMS`, in the same release, has the checksum of every file:

```sh
sha256sum -c --ignore-missing SHA256SUMS      # Linux
shasum -a 256 -c --ignore-missing SHA256SUMS  # macOS
```

On Windows, `Get-FileHash pra-VERSION-windows-x64.zip` in PowerShell (or
`certutil -hashfile FILE SHA256` in `cmd`) and compare by eye.

## macOS

The binaries are not signed, so Gatekeeper stops the first run. After
unpacking:

```sh
xattr -d com.apple.quarantine pra
```

## Other platforms

Anything FreePascal 3.2 targets should build; see [[Building]]. The
streams are the same bytes on every platform: a `.pra` made on one opens on
any other.
