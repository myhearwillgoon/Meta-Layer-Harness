# Contributing to Meta Layer Harness

Thank you for your interest in contributing! This document covers development setup, coding standards, and the PR process.

---

## 🛠️ Development Setup

```bash
# 1. Fork and clone
git clone https://github.com/<your-username>/meta-layer-harness.git
cd meta-layer-harness

# 2. Create virtual environment
python -m venv venv
source venv/bin/activate  # Linux/macOS
# venv\Scripts\activate   # Windows

# 3. Install dependencies
pip install -r requirements.txt
pip install -e ".[dev]"  # Install dev tools (pytest, ruff, mypy, black)

# 4. Configure environment
cp .env.example .env
# Edit .env with your API credentials (NEVER commit real keys)

# 5. Run tests
pytest tests/ -v
```

---

## 📝 Coding Standards

### Style

- **Formatter**: [Black](https://github.com/psf/black) (line length: 120)
- **Linter**: [Ruff](https://github.com/astral-sh/ruff)
- **Type Checker**: [mypy](https://mypy.readthedocs.io/) (Python 3.10+)

```bash
# Format code
black .

# Lint
ruff check .

# Type check
mypy .

# Run all checks
pytest tests/ -v && ruff check . && mypy .
```

### Naming Conventions

| Element | Convention | Example |
|---------|-----------|---------|
| Classes | PascalCase | `EmailAgent`, `ConflictEngine` |
| Functions | snake_case | `gather_events()`, `detect_conflicts()` |
| Constants | UPPER_SNAKE | `DAEMON_TICK_INTERVAL`, `HEALTH_THRESHOLD` |
| Private | Leading underscore | `_load_config()`, `_internal_state` |

### Architecture Principles

1. **Observer pattern for all monitoring** — new observation points go through `harness/observer.py`
2. **Rule injection points are immutable** — add new rules to `rules/rules.json`, don't hardcode
3. **No direct API calls from agents** — go through `pipeline/` for all LLM calls
4. **Config over code** — model routing, thresholds, and paths in `.env` or `config/`

---

## 🔄 Pull Request Process

### Before Submitting

- [ ] All tests pass (`pytest tests/ -v`)
- [ ] Code formatted (`black .`)
- [ ] No lint errors (`ruff check .`)
- [ ] Type check passes (`mypy .`)
- [ ] No sensitive data (API keys, internal paths)
- [ ] README/ARCHITECTURE updated if needed

### PR Template

```markdown
## Summary
<!-- What does this PR do? -->

## Changes
<!-- Key changes, new files, modified files -->

## Testing
<!-- How was this tested? -->

## Checklist
- [ ] Tests pass
- [ ] No sensitive data
- [ ] Docs updated
```

### Review Process

1. **Self-review** first (read your own diff)
2. **CI checks** must pass
3. **Maintainer review** — expect feedback on architecture alignment
4. **Merge** after approval

---

## 🐛 Reporting Issues

Use GitHub Issues with the following template:

```markdown
**Component**: <!-- daemon / pipeline / harness / agents / storage -->
**Severity**: <!-- critical / high / medium / low -->

### What happened?
<!-- Describe the bug -->

### Expected behavior?
<!-- What should happen -->

### Steps to reproduce?
<!-- 1. 2. 3. -->

### Environment?
<!-- Python version, OS, API provider -->
```

---

## 📐 Architecture Decisions

Major changes should follow the spec workflow:

1. **Proposal** → `proposal.md` update or new doc
2. **Requirements** → `requirements.md` update
3. **Design** → `design.md` update
4. **Implementation** → Code + tests

---

## 📄 License

By contributing, you agree your code will be licensed under the MIT License.

---

*Be water, my friend. 🐉*
