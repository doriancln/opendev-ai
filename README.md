# OpenDev AI

A small, open-source developer toolkit that helps inspect Python projects, identify common code-quality issues, and generate a starter project report.

> Status: early prototype. This project currently uses local, rule-based checks; it does not call an AI model.

## Features

- Scan Python files for common maintainability issues.
- Report long lines, TODO/FIXME markers, and missing module docstrings.
- Export a Markdown report.
- Run locally without API keys or external services.

## Quick start

Requires Python 3.10+.

```bash
python -m venv .venv
# macOS/Linux
source .venv/bin/activate
# Windows PowerShell
.venv\Scripts\Activate.ps1

pip install -e .
opendev-ai scan .
```

Write the report to a file:

```bash
opendev-ai scan ./src --output report.md
```

## Development

```bash
pip install -e ".[dev]"
pytest
```

## Roadmap

- [ ] Add configurable rules.
- [ ] Support JSON output.
- [ ] Add optional integrations with AI providers.
- [ ] Add CI checks and broader test coverage.

## Contributing

Issues and pull requests are welcome. Please include tests for new behavior and describe the motivation for changes.

## License

MIT. See [LICENSE](LICENSE).
