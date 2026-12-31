# rex-davenportvua-kit

Count lines, words and characters, with totals.

Small, dependency-free Python utility package generated for day-to-day file chores.
Standard library only — no third-party imports.

## Install

```bash
pip install -e .
```

## Usage

```bash
python -m rex_davenportvua_kit.cli --help
```

```python
from rex_davenportvua_kit.core import RexDavenportvuaTool

tool = RexDavenportvuaTool()
print(tool)
```

## Layout

```
rex_davenportvua_kit/
  __init__.py
  core.py
  cli.py
tests/
  test_core.py
```

## License

MIT © 2026 rex-davenportvua
