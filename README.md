## Snap to Imgur (Windows)

Small Windows utility to capture a selectable area of your screen and upload it to Imgur. The resulting image URL is copied to your clipboard automatically.

- **Author:** Al Mamun ([asifulmamun](https://github.com/asifulmamun))
- **Created:** 2025

### Requirements
- Windows 10/11
- Python 3.9+

### Imgur API credentials
This app uploads anonymously to Imgur using your application credentials.

1) Create an Imgur application at `https://imgur.com/account/settings/apps`.
2) After creating the app, note the Client ID and Client Secret.
3) Create a `.env` file in the project root (or set system environment variables) with:
```
IMGUR_CLIENT_ID=your_client_id_here
IMGUR_CLIENT_SECRET=your_client_secret_here
```

Both values are required by the script at startup.

### Install
```
pip install -r requirements.txt
```

### Run from source
```
python screenshot_uploader.py
```

### Usage
- Press `Ctrl + Alt + Space` to start selection.
- Drag with the left mouse button to select an area. Release to finish.
- The screenshot is uploaded to Imgur. The image URL is printed and copied to your clipboard, so you can paste it with `Ctrl + V`.
- The app closes after one upload; start it again for the next screenshot.
- Uploads are public and anonymous. Check what you selected before releasing the mouse.

### Demo
Watch the demo video here: [YouTube Demo](https://www.youtube.com/watch?v=Xq0BwFFWOxQ)

### Build a Windows EXE
1) Install PyInstaller:
```
pip install pyinstaller
```
2) Build:
```
pyinstaller --onefile --noconsole screenshot_uploader.py
```
3) The executable will be at `dist/screenshot_uploader.exe`.

Notes:
- Ensure a `.env` with `IMGUR_CLIENT_ID` and `IMGUR_CLIENT_SECRET` is placed next to the EXE (or set them as system environment variables) before running.

### Troubleshooting
- Startup error about Imgur credentials: ensure `.env` has both `IMGUR_CLIENT_ID` and `IMGUR_CLIENT_SECRET`.
- Upload error: check internet connectivity and that your Imgur Client ID/Secret are correct.
- No selection window appears: ensure the OpenCV window is not behind other windows; try Alt+Tab.
- Clipboard not updating: ensure no clipboard manager is blocking updates.

### Credits
- Imgur API — see apps page for api: `https://imgur.com/account/settings/apps`.

### AI / Agent docs
- [AGENTS.md](AGENTS.md): agent guide and rules ([CLAUDE.md](CLAUDE.md) points to it)
- [docs/index.md](docs/index.md): analysis, architecture, tasks and logs
