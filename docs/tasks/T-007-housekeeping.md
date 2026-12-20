# T-007: Pin dependencies, extend .gitignore, remove globals

**Status:** todo · **Priority:** low

## Goal

Pin dependencies, extend .gitignore, remove globals.

## Context

S5, problems 7 and 8. See [project-analysis.md](../project-analysis.md).

## Steps

1. Pin versions in `requirements.txt`
2. Add `__pycache__/`, `*.pyc`, `venv/`, `.venv/` to `.gitignore`
3. Move selection state into a small class

## Acceptance criteria

Fresh install uses the pinned versions.

## Related files

- `requirements.txt`
- `.gitignore`
- `screenshot_uploader.py`
