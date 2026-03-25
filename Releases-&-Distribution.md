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

## macOS Security Notice

macOS may block the application the first time it is opened.

This is expected because the app is not code-signed.

👉 See: **Running on macOS** page for full instructions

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