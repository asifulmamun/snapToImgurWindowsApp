# T-008: Add basic tests

**Status:** todo · **Priority:** low

## Goal

Add basic tests.

## Context

No tests exist. See [project-analysis.md](../project-analysis.md).

## Steps

1. Extract bbox calculation into a pure function
2. Test it and `upload_to_imgur` with a mocked request

## Acceptance criteria

`python -m pytest` passes.

## Related files

- `screenshot_uploader.py`
