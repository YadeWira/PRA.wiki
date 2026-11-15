# FreePascal pitfalls

Rules learned while writing PRA and its siblings, all measured and none
obvious. The first two are in `pas/pra.inc`.

- **`{$R+}` does not check pointer accesses.** `p[10]` with `p: PByte` reads
  out of range without any error. Validation works only on arrays.
- **With `{$Q+}`, `for i := 0 to n - 1` with unsigned `n` and `n = 0` raises
  `EIntOverflow`.** Lengths and indices are signed, and loops use `High()`.
- **On i386, `Int64` is not ordinal**: it cannot be a `for` variable nor a
  `case` expression, and the error only shows up when compiling for 32
  bits. Counters in `Integer` or `SizeInt`, `while` loops for 64-bit
  positions, `Cardinal()` casts in a `case`. Met several times in PRA:
  the i386 tests run before every push.
- **Pascal is case-insensitive.** A variable `version` shadows the constant
  `VERSION` without a warning; `pas/collisions.py` stops the build (it
  caught one in `DescribeStream`, 0.2.0).
- **On Unix, `TFileStream.Create(f, fmOpenRead)` takes an exclusive `flock`.**
  For reading: `fmOpenRead or fmShareDenyNone`.
- **`TThread.WaitFor` naps 100 ms at a time on Unix** when called from the
  main thread: every small file was 100 ms slower. The verifier is a bare
  thread (`BeginThread`, `WaitForThreadTerminate`), and the command joins
  its threads through an event (`pas/prathread.pas`, from PJA).
- **`System.ProcessorCount` is 1 on Unix** in FPC 3.2.2: `pas/pracpu.pas`
  counts the processors itself.
- **`packed` is a reserved word**: a field named so does not compile
  (PICT, 0.1.0).
- **The signal handler's type is `SigActionHandler`.** `SigActionHandler_t`
  exists on Linux only (PJA met it on macOS).
- **On Windows the unit `Windows` goes before `SysUtils`** in the uses, or
  `SysUtils`'s names are hidden by `Windows`' (PPA's note).
- **Not FreePascal, but the shell the tools run in: zsh is not bash.** A
  glob that matches nothing aborts the whole command; a variable holding a
  command is not split into words.
