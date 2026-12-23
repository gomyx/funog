# funog

funog checks version lists for strings that are not semantic versions: a small Python CLI tool with no dependencies that exits non-zero when it finds any.

Reads one version per line, such as a tag list, and reports entries that do not follow SemVer 2.0.0.

## Install

```sh
git clone https://github.com/gomyx/funog
cd funog
```

It needs Python 3.10 or newer and nothing else: the whole tool is `main.py`.

## Usage

```sh
python3 main.py sample.txt
```

Pass several files at once, or `-` to read standard input. From your own code:

```python
from main import check

with open("sample.txt", encoding="utf-8") as f:
    for line, message in check(f.read()):
        print(line, message)
```

## What it checks

- A string that does not match the SemVer 2.0.0 grammar, such as `1.2` or `01.2.3`.
- A version written with a leading `v`; it is reported separately because many tools accept it.
- Pre-release and build parts such as `-rc.1` and `+build.5` are accepted.

## Options

| Option | Effect |
|---|---|
| `--json` | print one JSON object per finding |
| `--quiet` | print nothing; only set the exit status |
| `--max N` | stop after N findings |

## Example

Running it on the `sample.txt` file in this repository prints:

```text
sample.txt:2: 'v1.1.0' has a leading v; SemVer strings do not
sample.txt:3: '1.2' is not a semantic version
sample.txt:5: '01.3.0' is not a semantic version
sample.txt:7: '3.0.0-beta..1' is not a semantic version
```

## Exit status

`0` when nothing is found, `1` when there are findings, `2` when a file cannot be read.

## Use in CI

Run `python3 main.py <files>` as a build step. The job fails when funog finds strings that are not semantic versions in your version lists, and the log shows each file and line. Add `--json` if another tool reads the output.

## Design

- Findings are sorted by line, so two runs over the same input print the same report.
- Findings go to standard output and errors to standard error.
- No network access, no configuration file and no dependencies; flags only.

## FAQ

**Does it change my files?**
No. funog only reads its input and never writes to it.

**Can it check many files at once?**
Yes. Pass them all on the command line; the exit status covers the whole run.

## Background

Numeric identifiers in SemVer must not have leading zeros, so 1.02.0 is invalid. A pre-release version sorts before the release it precedes: 1.0.0-rc.1 comes before 1.0.0. Build metadata after a plus sign is ignored when versions are compared. Git tags usually carry a leading v, which is a naming habit and not part of SemVer itself.

## Limitations

It checks the syntax of each version, not the order of the list.

## License

MIT. See [LICENSE](LICENSE).
