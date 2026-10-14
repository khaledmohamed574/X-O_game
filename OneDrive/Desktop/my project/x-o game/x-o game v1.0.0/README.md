# X-O Game

Simple Tic-Tac-Toe (X-O) game written in Python. The project includes both a
command-line interface (CLI) and a graphical user interface (GUI) built with
Tkinter.

## Key files
- `main.py`: Entry point. Runs the CLI game and can launch the GUI.
- `gui_game.py`: The Tkinter-based graphical interface.
- `LICENSE`: Project license.

## Requirements
- Python 3.8 or newer. Tkinter is typically included with standard Python
	installations on Windows.

No external packages are required. If you add dependencies later, list them
in `requirements.txt` and install with:

```
pip install -r requirements.txt
```

## Running
- Run the CLI game:

```
python main.py
```

- Run the GUI directly:

```
python gui_game.py
```

## Preparing for GitHub
If you don't already have a GitHub repository, create one on GitHub and then
connect it to your local repository and push:

1. Remove the old remote (if present) and add your new `origin` remote:

```
git remote remove origin
git remote add origin https://github.com/<USERNAME>/<REPO>.git
```

2. Push the main branch:

```
git branch -M main
git push -u origin main
```

You will need to authenticate with GitHub (HTTPS using a personal access token
or SSH key).

## Want me to push for you?
I can run the Git commands to set the remote and push if you provide the
repository URL (`https://github.com/USERNAME/REPO.git`). Alternatively I can
guide you step-by-step.
