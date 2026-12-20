# T-006: Fix preview colours, scaling, multi-monitor and empty selection

**Status:** todo · **Priority:** medium

## Goal

Fix preview colours, scaling, multi-monitor and empty selection.

## Context

Problems 2, 3, 4. See [project-analysis.md](../project-analysis.md).

## Steps

1. Convert RGB to BGR before `imshow`
2. Use a full-screen window and make the process DPI-aware
3. Consider `ImageGrab.grab(all_screens=True)`
4. Ignore boxes smaller than a few pixels

## Acceptance criteria

Box matches the captured area at 100% and 150% scaling.

## Related files

- `screenshot_uploader.py`
