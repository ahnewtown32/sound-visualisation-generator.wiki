# Releases & Distribution

## Overview

Prebuilt versions of the application are available via GitHub Releases.

These releases allow users to run the application without setting up a development environment.

---

## Available Downloads

Each release includes:

- **Windows:** `SoundVisualiser-windows.zip`
- **macOS:** `SoundVisualiser-macos.zip`

---

## Running the Application

1. Download the appropriate file for your operating system
2. Extract the `.zip` file
3. Run:
   - Windows: `SoundVisualiser.exe`
   - macOS: `SoundVisualiser.app`

---

## macOS Security Warning

When opening the application on macOS, you may see:

"SoundVisualiser.app cannot be opened because it is from an unidentified developer"

### Why this happens

macOS uses a security feature called Gatekeeper which blocks unsigned applications.

### How to fix

1. Open System Settings → Privacy & Security  
2. Click "Open Anyway"  
3. Confirm the prompt  

### Alternative

- Right-click the app → Open → Open

## More Information

For additional details, see Apple’s official documentation:
[Open apps safely on your Mac](https://support.apple.com/en-gb/102445)

---

## How Releases Are Built

Releases are automatically created using GitHub Actions.

When a version tag (e.g. `v0.1.0`) is pushed:

- The project is built on Windows and macOS runners
- PyInstaller is used to create executables
- Files are packaged into `.zip` archives
- Artifacts are uploaded to the GitHub Release page

---

## Why Separate Builds Are Needed

PyInstaller is not a cross-compiler.

This means:
- Windows builds must be created on Windows
- macOS builds must be created on macOS

---

## Notes

- The project is currently in early development
- Release builds may be experimental