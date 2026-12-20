# T-002: Keep Imgur deletehash so uploads can be deleted

**Status:** todo · **Priority:** medium

## Goal

Keep Imgur deletehash so uploads can be deleted.

## Context

S2. See [project-analysis.md](../project-analysis.md).

## Steps

1. Save link and deletehash with a timestamp to a local file (for example `data.txt`, already git-ignored)
2. Document how to delete an image

## Acceptance criteria

Each upload has a stored deletehash.

## Related files

- `screenshot_uploader.py`
- `README.md`
