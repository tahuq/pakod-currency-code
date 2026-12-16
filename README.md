# pakod-currency-code

pakod-currency-code validates locale identifiers for currency code and reports problems in a stable, sortable format.

Currency code checks for locale identifiers (python, single file, no dependencies)


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
- [FAQ](./FAQ.md): common questions about currency code
- [Changelog](./CHANGELOG.md): what changed in each release
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/tahuq/pakod-currency-code/releases) and [wiki](https://github.com/tahuq/pakod-currency-code/wiki)

## Quick start

```sh
python -m pakod-currency-code sample.locale
```

From code:

```python
from main import run

code = run(["--apply", "sample.locale"])
raise SystemExit(code)
```

Returns 0 if nothing was found, 1 if any check failed, 2 if the input could not be read.

## The problem

Number formatting swaps comma and period between locales. That alone justifies a check. Add the fact that script subtags like zh-Hant matter more than region for Chinese.

## Setup

```sh
pip install git+https://github.com/tahuq/pakod-currency-code
```

Zero dependencies; requires Python 3.10 or newer.

## Checks

- Sorting order depends on locale, not on code point order.
- BCP 47 tags use hyphens while POSIX locales use underscores.
- Fallback chains decide what a user sees when a translation is missing.

## Command-line options

| Option | Effect |
|---|---|
| `--no-output` | only the exit status matters |
| `--stop` | halt after the first failing check |
| `--json` | emit a JSON array of findings |
| `--apply` | write fixes to a new file |
| `--first N` | check only the first N locales |

## Not supported

Pathological inputs may be slow; correctness wins.

## Common questions

**Same input, same output?**
Yes, byte for byte.

**CI friendly?**
Yes; exit status plus optional JSON.

**Does it touch the original locale identifiers?**
Never. Fixes, if requested, go to a new file.


## Reporting issues

Please paste the exact input; most bugs are edge cases.

## Reference

Number formatting swaps comma and period between locales. Script subtags like zh-Hant matter more than region for Chinese. Sorting order depends on locale, not on code point order. BCP 47 tags use hyphens while POSIX locales use underscores. Fallback chains decide what a user sees when a translation is missing. Plural rules vary: some languages have six plural forms.

## Example run

```
[FIXABLE] pakod-currency-code locale=1 number formatting swaps comma and period between locales
[OK] pakod-currency-code locale=2 script subtags like zh-Hant matter more than region for Chin
[WARN] pakod-currency-code locale=3 sorting order depends on locale, not on code point order
[FIXABLE] pakod-currency-code locale=4 BCP 47 tags use hyphens while POSIX locales use underscores
[FIXABLE] pakod-currency-code locale=5 fallback chains decide what a user sees when a translation i
[FIXABLE] pakod-currency-code locale=6 plural rules vary: some languages have six plural forms
[WARN] pakod-currency-code locale=7 number formatting swaps comma and period between locales
[OK] pakod-currency-code locale=8 script subtags like zh-Hant matter more than region for Chin
[WARN] pakod-currency-code locale=9 sorting order depends on locale, not on code point order
```

## How it is tested

Tests run every check against small inputs and compare the result with a golden file. Regressions get a new golden file.

## Principles

Stable ordering of results. Results on stdout, errors on stderr. Fails closed; options open it up.

## Releases

- 0.1.0 published as a GitHub release.
