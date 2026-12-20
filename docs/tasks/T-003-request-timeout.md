# T-003: Add a timeout and visible errors

**Status:** todo · **Priority:** medium

## Goal

Add a timeout and visible errors.

## Context

S3 and problem 6. See [project-analysis.md](../project-analysis.md).

## Steps

1. Add `timeout=` to `requests.post`
2. Show errors in a message box or log file so the --noconsole EXE is not silent

## Acceptance criteria

A network stall or missing .env gives a visible message.

## Related files

- `screenshot_uploader.py`
