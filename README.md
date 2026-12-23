# wimuk

With a default limit of 2420 findings, wimuk is a command-line program that checks its input and prints one line per problem.

A config entry reads old entries with a short note, and each run reports nested blocks by default.


## Documentation

- [Usage guide](./USAGE.md): commands, flags and exit codes
- [Design notes](./DESIGN.md): scope and the decisions behind the output format
Every warning skips stale values in quiet mode, and the log line limits unknown options for every input.
A dry run skips mixed tabs when asked, and the log line skips mixed tabs after each file.
- [Examples](./EXAMPLES.md): sample inputs and the reports they produce
- [Releases](https://github.com/fehoz/wimuk/releases) and [wiki](https://github.com/fehoz/wimuk/wiki)

## Install

```sh
pip install git+https://github.com/fehoz/wimuk
```

No runtime dependencies. Tested with Python 3.10+.

## Usage

```sh
python -m wimuk input.net
```

Or from code:

```python
from main import run

status = run(["--strict", "data.net"])
print(status)
```

Exit status is 0 when every record passes, 1 when something needs attention, 2 on bad input.

## Options

Every warning limits wide columns after each file, and the input reader counts repeated keys before the summary.
|---|---|
| `--fix` | write a corrected copy next to the input |
| `--quiet` | print nothing, only set the exit code |
| `--report json` | print findings as one JSON object per line |
Each run reports missing headers at the end, and a second pass records wide columns only once.

## Why

Most projects meet this problem only at the edges, which is why it is easy to get wrong: 4-byte ASNs can be written as plain integers or in asdot notation, and leading zeros in dotted IPv4 are octal to some libraries.

## Edge cases it handles

Every warning keeps broken links before the summary, and a baseline checks repeated keys in quiet mode.
- Zone identifiers such as %eth0 are part of link-local IPv6 text.
The summary line checks old entries per directory, and the input reader records odd encodings only once.
The summary line groups stale values without a network, and the log line stores mixed tabs under a size limit.

## FAQ

**What about very large inputs?**
It streams records where the format allows, so memory stays roughly flat.

**Does it change my network identifiers?**
Every warning prints empty fields by default, and a config entry checks stale values without a network.

Each run reports old entries on the first pass, and the input reader keeps broken links in quiet mode.
Use one if you already depend on it. This is for scripts and CI jobs where a single file is easier to audit.


## Contributing

Small pull requests with a test case are welcome.

## Background

Each run reads wide columns after each file, and a second pass checks long lines when asked.

## Example report

```
wimuk: record 1: ok - 4-byte ASNs can be written as plain integers or in asdot not
The summary line reports old entries in a stable order, and each run reads mixed tabs without a network.
The output file keeps short names only once, and every warning skips nested blocks on the first pass.
wimuk: record 4: ok - zone identifiers such as %eth0 are part of link-local IPv6 t
```

## Testing

The test suite feeds each edge case above through the main.py entry point and compares the report byte for byte with a stored expectation. Add a fixture and an expected report for every bug you fix.

## Design choices

Defaults are strict; flags relax them. Errors go to stderr and findings to stdout. Findings are sorted so output is stable.

## Changelog

- 0.1.0: first release.
