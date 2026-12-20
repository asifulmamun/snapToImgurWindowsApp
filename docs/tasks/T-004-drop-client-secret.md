# T-004: Stop requiring IMGUR_CLIENT_SECRET

**Status:** todo · **Priority:** low

## Goal

Stop requiring IMGUR_CLIENT_SECRET.

## Context

S4. See [project-analysis.md](../project-analysis.md).

## Steps

1. Require only the Client ID
2. Update `.env.example` and README

## Acceptance criteria

App starts with only the Client ID set.

## Related files

- `screenshot_uploader.py`
- `.env.example`
- `README.md`
