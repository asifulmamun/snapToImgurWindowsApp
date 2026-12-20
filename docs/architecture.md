# Architecture

One script: `screenshot_uploader.py`.

## Flow

```text
start → load .env → check IMGUR_CLIENT_ID and IMGUR_CLIENT_SECRET (raise if missing)
      → pynput GlobalHotKeys waits for Ctrl+Alt+Space
on hotkey (on_activate)
      → ImageGrab.grab() full primary screen → numpy array
      → OpenCV window "Select Area" shows it; mouse_callback draws a green box
      → mouse up: store end point, close window
      → capture_selected_area(): ImageGrab.grab(bbox) of the selected box
      → upload_to_imgur(): PNG in memory → POST https://api.imgur.com/3/image
      → link → pyperclip.copy → print
      → os._exit(0)  (app ends)
```

## Functions

| Function | Role |
|----------|------|
| `capture_selected_area` | Builds the bbox from the global start/end points and grabs it |
| `upload_to_imgur` | Sends PNG bytes with `Authorization: Client-ID ...`, returns `data.link` or `None` |
| `copy_to_clipboard` | `pyperclip.copy` |
| `mouse_callback` | Left down / move / up handling for the selection |
| `on_activate` | Hotkey handler that runs the whole capture and upload |
| `main` | Registers the hotkey and blocks |

## Environments

Windows 10/11 only (README). Run from source with Python, or as `dist/screenshot_uploader.exe` built by PyInstaller with `.env` next to it.
