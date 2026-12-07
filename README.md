# startup-hook-check

See which `.pth` lines in a wheel or site-packages run code at every Python start, without running them.

[![Checks](https://github.com/bde-labs/startup-hook-check/actions/workflows/checks.yml/badge.svg)](https://github.com/bde-labs/startup-hook-check/actions/workflows/checks.yml) ![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-blue) ![Zero Dependencies](https://img.shields.io/badge/dependencies-none-brightgreen) ![MIT License](https://img.shields.io/badge/license-MIT-green)

## Quickstart

```sh
# Run once without installing
uvx --from git+https://github.com/bde-labs/startup-hook-check startup-hook-check path/to/package.whl

# Or install the command
pipx install git+https://github.com/bde-labs/startup-hook-check

# Or run from a clone
git clone https://github.com/bde-labs/startup-hook-check.git && cd startup-hook-check
python3 -B -m startup_hook_check.cli samples/clean
bash check    # unit tests plus the sample runs
```

Exit 0:

```console
$ python3 -B -m startup_hook_check.cli samples/clean
no findings (1 files scanned)
```

Exit 1:

```console
$ python3 -B -m startup_hook_check.cli samples/hook
hook_demo.pth:3: pth-import: .pth line runs code at every Python start
findings: 1, allowed: 0 (1 files scanned)
```

## Details

This offline tool reports Python start-up code and lines it cannot classify. It is not a malware scanner. It never installs, imports, unpacks, or runs anything it scans.

From this directory, run `python3 -B -m startup_hook_check.cli samples/hook`. Pass a wheel file, an unpacked wheel folder, or a site-packages folder. Use `python3 -B -m startup_hook_check.cli --allow samples/allow.txt samples/hook` to apply an allowlist. Exit status is 0 for no findings, 1 for findings, and 2 for errors.

Allowlist entries contain the startup file's base name, one space, and the lowercase SHA-256 of the exact UTF-8 line. They apply only to import and start entry lines. Line numbers use Python's `splitlines()`, including its handling of line separators beyond newline. Findings never print line content.

Run `bash check` to run the tests and sample checks.


## Contributing

Report bugs and false positives at https://github.com/bde-labs/startup-hook-check/issues. Ask questions and propose rules at https://github.com/bde-labs/startup-hook-check/discussions. Run `bash check` before you open a pull request.
