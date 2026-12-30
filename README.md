# rofuv

rofuv checks CSV files for width map problems and prints a short, stable report you can diff in CI.

rofuv: compact csv utility for width map (python)


## Links

- [Releases](https://github.com/gomyx/qudon/releases) and [wiki](https://github.com/gomyx/qudon/wiki)

## Install

```sh
pip install git+https://github.com/gomyx/qudon
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m rofuv input.csv
```

Or from code:

```python
from main import run

status = run(["--strict", "data.csv"])
print(status)
```

Exit status is 0 when every row passes, 1 when something needs attention, 2 on bad input.

## Options

| Flag | What it does |
|---|---|
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
| `--strict` | fail on the first problem instead of collecting all of them |

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: Excel adds a BOM and may use semicolons in some locales, and header names often differ only in case, spaces or punctuation.

## Edge cases it handles

- RFC 4180 is followed loosely; quoted newlines inside fields are common.
- Empty trailing columns change the field count per row.
- Mixed line endings appear when files are concatenated.

## FAQ

**Why not use a bigger library?**
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.

**Is the output stable?**
Yes. Findings are sorted, so two runs over the same input produce identical output.

**What about very large inputs?**
It streams rows where the format allows, so memory stays roughly flat.

**Does it change my CSV files?**
Only with `--fix`, and then it writes a new file; the input is never modified in place.


## Contributing

Issues with a minimal failing input are the most useful kind of report.

## Background

Excel adds a BOM and may use semicolons in some locales. Header names often differ only in case, spaces or punctuation. RFC 4180 is followed loosely; quoted newlines inside fields are common. Empty trailing columns change the field count per row. Mixed line endings appear when files are concatenated. Numeric-looking IDs lose leading zeros when opened in spreadsheets.

## Example report

```
rofuv: row 1: warn - Excel adds a BOM and may use semicolons in some locales
rofuv: row 2: warn - header names often differ only in case, spaces or punctuatio
rofuv: row 3: warn - RFC 4180 is followed loosely; quoted newlines inside fields 
rofuv: row 4: fix - empty trailing columns change the field count per row
rofuv: row 5: warn - mixed line endings appear when files are concatenated
rofuv: row 6: fix - numeric-looking IDs lose leading zeros when opened in spread
rofuv: row 7: fix - Excel adds a BOM and may use semicolons in some locales
rofuv: row 8: fix - header names often differ only in case, spaces or punctuatio
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

The parser never guesses silently; it reports ambiguity. Defaults are strict; flags relax them. There is no configuration file, only flags.

## Changelog

- 0.1.0: first release.
