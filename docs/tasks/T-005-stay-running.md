# T-005: Keep the hotkey active after a capture

**Status:** todo · **Priority:** medium

## Goal

Keep the hotkey active after a capture.

## Context

Problem 1. See [project-analysis.md](../project-analysis.md).

## Steps

1. Remove `os._exit(0)`; reset selection state after each capture
2. Add a way to quit (tray icon or hotkey)

## Acceptance criteria

Several captures work in one session.

## Related files

- `screenshot_uploader.py`
