# Releases & Distribution

## Overview

Prebuilt versions of the application are available via GitHub Releases.

These releases allow users to run the application without setting up a development environment.

---

## Available Downloads

Each release includes:

- **Windows:** `SoundVisualiser-windows.zip`
- **macOS:** `SoundVisualiser-macos.zip`
- **Linux:** `SoundVisualiser-linux.tar.gz`

---

## Running the Application
### Windows and macOS
1. Download the appropriate file for your operating system
2. Extract the `.zip` file
3. Run:
   - Windows: `SoundVisualiser.exe`
   - macOS: `SoundVisualiser.app`

### Linux
1. Download `SoundVisualiser-linux.tar.gz`
2. Extract the archive:

```bash
tar -xzf SoundVisualiser-linux.tar.gz
```

3. Navigate into the extracted folder
4. Run:

```bash
./SoundVisualiser
```

   You may need to make the file executable:

```bash
chmod +x SoundVisualiser
```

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

- Right-click the app --> Open --> Open

## More Information

For additional details, see Apple’s official documentation:
[Open apps safely on your Mac](https://support.apple.com/en-gb/102445)

---

## How Releases Are Built

Releases are automatically created using GitHub Actions.

When a version tag (e.g. `v0.1.0`) is pushed:

- The project is built on Windows, macOS and Linux (Ubuntu) runners
- PyInstaller is used to create executables
- Files are packaged into platforms specific archives:
  - .zip (Windows/macOS)
  - .tar.gz (Linux)
- Artifacts are uploaded to the GitHub Release page

---

## Why Separate Builds Are Needed

PyInstaller is not a cross-compiler.

This means:
- Windows builds must be created on Windows
- macOS builds must be created on macOS
- Linux builds must be created on Linux

---

## Notes

- The project is currently in early development
- Release builds may be experimental
- Linux builds are currently distributed as a packaged executable (**AppImage** support planned for future releases)