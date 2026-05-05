# First Things First! 

This page explains how to set up the development environment and run the application locally.

The project currently supports **Linux, Windows and macOS environments**.  
Any environments not mentioned have not yet been tested.


## Prerequisites

Before setting up the project, ensure the following tools are installed:

- **Python 3.11+**
- **Git**
- A Unix-like shell (bash)

You can verify Python is installed with:

```bash
python3 --version
```



### Clone the Repository

First clone the repository from GitHub:

```bash
git clone https://github.com/ahnewtown32/sound-visualisation-generator.git
cd sound-visualisation-generator
```

### Run the Setup Script

The repository includes a setup script that prepares the development environment automatically.
Run:

```bash
bash scripts/setup.sh
```

The script will:

1. Create a Python virtual environment (.venv) if it does not already exist
2. Activate the virtual environment
3. Upgrade pip
4. Install project dependencies from:
* requirements.txt
* requirements-dev.txt
5. Install the project in editable mode

After the script completes, the environment is ready to use.

***

## Running the Application

Start the application with:

```bash
python3 main.py
```

The GUI should be viewable.


### Activating the Virtual Environment Later

If you open a new terminal session and activate the virtual environment manually, you can run the app and/or tests.

Linux/MacOS:

```bash
source .venv/bin/activate
```
***

## Installed Dependencies

Runtime dependencies:
- customtkinter
- pillow

Development dependencies:
- pytest
- pytest-cov
- ruff

***

## Next Steps

After installation you may want to read:
- User Guide - explains the graphical interface and controls
- Developer Guide - explains the project structure and contribution workflow
- Testing & CI - explains linting, testing, and the CI pipeline