# Project analysis

Date: 2026-12-20. Based on the `main` branch as uploaded (zip comment `8ed395f`).

## Summary

- **Name:** Snap to Imgur (Windows), repo `snapToImgurWindowsApp`.
- **Type:** small Windows desktop utility in one Python file. Press `Ctrl+Alt+Space`, drag over an area, the area is uploaded to Imgur and the link goes to the clipboard.
- **Author:** Al Mamun (GitHub `asifulmamun`). Archive files dated 2025-09-18.
- **Stack:** Python 3.9+, `pynput` (global hotkey), `Pillow` `ImageGrab` (screen capture), `opencv-python` + `numpy` (selection window), `requests` (upload), `pyperclip` (clipboard), `python-dotenv` (config). Optional PyInstaller one-file EXE.
- **Config:** `IMGUR_CLIENT_ID`, `IMGUR_CLIENT_SECRET` from `.env` or the system environment (`.env.example`).
- **Tests / lint / CI:** none. `python -m py_compile screenshot_uploader.py` passes.

## Strengths

- Short, readable, one file.
- Credentials come from the environment; `.env` is git-ignored and only a placeholder `.env.example` is committed.
- README covers setup, run, EXE build and troubleshooting.

## Security and privacy risks

| # | Severity | Risk | Where |
|---|----------|------|-------|
| S1 | Medium | Screenshots are uploaded at once, anonymously and publicly, with no confirm step. A selection that shows passwords, chats or documents becomes a public link. | `screenshot_uploader.py` `on_activate` |
| S2 | Medium | Imgur returns a `deletehash` for anonymous uploads; the app throws it away, so an uploaded image can never be deleted. | `upload_to_imgur` |
| S3 | Low | `requests.post` has no timeout, so a stalled network hangs the app. | `upload_to_imgur` |
| S4 | Low | No secrets in the repo. `IMGUR_CLIENT_SECRET` is required but never used, so users are asked to store a secret for nothing. | top of `screenshot_uploader.py` |
| S5 | Low | Dependencies are unpinned in `requirements.txt`; a future major release can break or change behaviour. | `requirements.txt` |

## Problems and tech debt

1. **One shot only.** After the first capture the script calls `os._exit(0)`, so the hotkey works once per launch.
2. **Colours in the preview are swapped.** `ImageGrab` gives RGB but OpenCV shows BGR, so red and blue swap in the selection window (the uploaded image is fine).
3. **Coordinates can be wrong.** The window is `cv2.WINDOW_NORMAL` (resizable, not full screen), and Windows display scaling or a second monitor can make window coordinates differ from screen pixels. `ImageGrab.grab()` also captures only the primary screen.
4. **Empty selection.** A click without a drag gives a zero-size box; `ImageGrab.grab` then fails or returns an empty image.
5. **No cancel.** There is no Esc handling; `cv2.waitKey(0)` waits for a key, so after the mouse is released the flow may wait until a key is pressed (needs checking on Windows).
6. **Silent errors in the EXE.** The build uses `--noconsole`, so `print` output and the startup `ValueError` (missing credentials) are invisible; the app just does not start or does nothing.
7. Globals (`start_x`, `screen_copy`, ...) hold selection state.
8. `.gitignore` misses `__pycache__/`, virtual environments and `*.pyc`.

## Missing tests

None. The pure parts that could be tested: bbox calculation from two points, and the upload function with a mocked `requests.post`.
