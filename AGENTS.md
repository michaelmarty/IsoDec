# IsoDec Package Guide

This file applies to the independently packaged Python/native IsoDec project in
`public/IsoDec/`.

- Keep Python 3.9 compatibility unless package metadata is deliberately changed.
- Put regression coverage in `tests/` and follow its `pytest` style.
- `extern/IsoGen/` is a nested Git repository/submodule. Do not modify it unless
  the task explicitly includes IsoGen.
- Inspect `isodec/`, relevant tests, `pyproject.toml`, bindings, and the IsoGen
  boundary as appropriate to the change.
- Build native behavior through the Python package so the same integration used
  for wheels is exercised.

From `public/IsoDec`, the maintained full validation is:

```shell
git submodule update --init --recursive
python -m pip install -e ".[test]"
python -m pytest
```

Run focused tests first. Do not initialize the submodule or install dependencies
merely to validate documentation or an isolated Python change.
