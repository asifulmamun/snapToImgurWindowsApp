# AGENTS.md

## Project

**Snap to Imgur (Windows)**: press `Ctrl+Alt+Space`, drag over part of the screen, the area is uploaded to Imgur and the link is copied to the clipboard. One Python file. Author: Al Mamun (`asifulmamun`).

## Stack

Python 3.9+, pynput, Pillow ImageGrab, opencv-python, numpy, requests, pyperclip, python-dotenv. Windows 10/11. Optional PyInstaller EXE.

## Hard rules

1. Do not commit or push. Print a commit message only.
2. Do not install packages or start the app. Give the command; the user runs it.
3. Change only what the task asks. Record other issues as tasks.
4. Never commit `.env` or real Imgur credentials.
5. Uploads are public; do not add automatic uploads without a confirm step (see T-001).

## Key commands

```bash
python -m py_compile screenshot_uploader.py   # syntax check (safe to run)
pip install -r requirements.txt                # user runs
python screenshot_uploader.py                  # user runs
pyinstaller --onefile --noconsole screenshot_uploader.py   # user runs
```

## Read next

- [docs/index.md](docs/index.md): map of all docs
- [docs/project-analysis.md](docs/project-analysis.md): problems and risks
- [docs/architecture.md](docs/architecture.md): flow and functions
- [docs/tasks/index.md](docs/tasks/index.md): open tasks
- [.claude/skills/task-log-manage/SKILL.md](.claude/skills/task-log-manage/SKILL.md): how to track tasks and logs
- [docs/log/index.md](docs/log/index.md): history, read only when needed
