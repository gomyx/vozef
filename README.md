# lovos

I wrote lovos after the third time token export in color values broke a release; it is one Python file.

lovos - token export for color values, in Python

## More docs

- [Usage](./USAGE.md)
- [Design](./DESIGN.md)
- [Releases](https://github.com/gomyx/lovos/releases)
- [Wiki](https://github.com/gomyx/lovos/wiki)

## Motivation

The short version: HSL lightness is not perceptually uniform; OKLCH is closer. Also, named CSS colors differ slightly from X11 names with the same spelling.

## Running it

```sh
python -m lovos sample.color
```

From code:

```python
from main import run

code = run(["--format ndjson", "sample.color"])
raise SystemExit(code)
```

Exit codes: 0 clean, 1 findings, 4 unreadable input.

## What it catches

- WCAG contrast uses relative luminance, not perceived lightness.
- SRGB values are gamma-encoded, so averaging them darkens the result.
- Hex colors come in 3, 4, 6 and 8 digit forms.
- Alpha may be written as 0-1 or as a percentage.

## Getting it

```sh
pip install git+https://github.com/gomyx/lovos
```

Single file, standard library only. Works on Python 3.10 or newer.

## Flags

| Option | Effect |
|---|---|
| `--format ndjson` | one JSON object per finding |
| `-` | read from stdin |
| `--fail-fast` | stop at the first finding |
| `--write` | save a repaired copy as <input>.fixed |
| `--silent` | suppress output; rely on the exit code |

## Known gaps

Malformed colors are flagged, not repaired.

## Helping out

If it mis-reports something, attach the input; that is all I need.

## Notes on color values

HSL lightness is not perceptually uniform; OKLCH is closer. Named CSS colors differ slightly from X11 names with the same spelling. WCAG contrast uses relative luminance, not perceived lightness. SRGB values are gamma-encoded, so averaging them darkens the result. Hex colors come in 3, 4, 6 and 8 digit forms. Alpha may be written as 0-1 or as a percentage.

## Sample output

```
lovos [pass] color #1: HSL lightness is not perceptually uniform; OKLCH is closer
lovos [repair] color #2: named CSS colors differ slightly from X11 names with the sam
lovos [pass] color #3: WCAG contrast uses relative luminance, not perceived lightne
lovos [repair] color #4: sRGB values are gamma-encoded, so averaging them darkens the
lovos [repair] color #5: hex colors come in 3, 4, 6 and 8 digit forms
lovos [note] color #6: alpha may be written as 0-1 or as a percentage
```

## Tests

Each rule has a fixture under tests/ and an expected report; the runner diffs them exactly. A fixed bug gets a new fixture.

## Choices made

Findings go to stdout, diagnostics to stderr. Ambiguity is reported, never guessed. Output is ordered still and reproducible.

## History

- v0.1.0: initial tagged release.
