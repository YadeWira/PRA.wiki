# Source layout

```
pas/            the Pascal sources, one unit per layer
  pra.inc         options every unit includes ($R+, $Q+ mandatory)
  prablake3.pas   BLAKE3-128
  praarith.pas    binary arithmetic coder and adaptive bit counters
  praraster.pas   what a parser reports: the layout of the pixels
  pralimits.pas   every limit, in one place
  prapnm.pas      the Netpbm parser
  collisions.py   finds identifiers that clash case-insensitively
  run_tests.sh    the layer suite
  tests/          one test_*.pas per unit, plus small tools
tests/          small synthetic samples (never real-world files)
doc/            FORMATS.md, POLICY.md
.github/        the CI
```

## Rules

- **Range and overflow checks are on** in every unit; a unit does not
  compile without them. A `-dPRA_FAST` build may turn them off in the model
  and the coders only, never in the parsers. Validation works on arrays,
  not pointers: `$R+` does not check pointer accesses.
- **C and assembly only where a measurement says they pay**, each routine
  with a Pascal twin and a test comparing the two.
- **No floating point in the model**: the same bytes on every platform.
- Code, comments, documents and commits in English.
