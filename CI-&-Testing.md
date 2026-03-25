## Running Checks Locally

Before pushing changes, it is recommended to run:

``` bash
ruff check .
ruff format --check .
pytest
```

These commands: - check code style - ensure formatting consistency - run
the test suite

------------------------------------------------------------------------

## Running Tests in Docker

The project includes a development container. Tests can be run inside
Docker using:

``` bash
docker compose run --rm dev pytest
```

This provides a consistent testing environment across different systems.

------------------------------------------------------------------------

## Continuous Integration

GitHub Actions is used to automatically run checks on pushes and pull
requests.

The CI pipeline performs the following steps: - Installs project
dependencies\
- Runs linting checks (ruff)\
- Runs formatting checks\
- Executes the test suite (pytest)

This helps ensure that changes do not introduce errors into the
codebase.

------------------------------------------------------------------------

## GUI Testing

The project includes tests for the graphical interface built with
CustomTkinter.

These tests currently verify: - The application can be created
successfully\
- The window title is correct\
- Default values are set correctly\
- Sliders initialise with expected values

------------------------------------------------------------------------

## Headless Environment Issue

### Problem

CI systems and Docker containers often run in headless environments,
meaning they do not have access to a graphical display server.

Tkinter requires a display environment to create windows.

As a result, GUI tests may fail in CI even when the application works
correctly on a local machine.

------------------------------------------------------------------------

## Workaround Implemented

### Skip if Tkinter is not installed

``` python
pytest.importorskip(
    "tkinter",
    reason="Tkinter is not available in this environment.",
    exc_type=ImportError,
)
```

### Skip on headless Linux systems

``` python
import sys, os, pytest

if sys.platform.startswith("linux") and os.environ.get("DISPLAY") is None:
    pytest.skip(
        "No display available for Tkinter GUI tests on headless Linux.",
        allow_module_level=True,
    )
```

------------------------------------------------------------------------

## Why This Approach Is Used

This ensures: - CI does not fail due to environment limitations\
- GUI tests still run locally\
- The pipeline remains stable

------------------------------------------------------------------------

## Local GUI Testing

GUI functionality should be tested locally on a system with a graphical
interface (e.g. macOS or Linux desktop).

------------------------------------------------------------------------

## Test Structure Notes

The GUI tests create the app using:

``` python
def create_app():
    app = SoundVisualisationApp()
    app.withdraw()
    return app
```

The `withdraw()` call prevents the GUI window from appearing during
tests.

Each test ends with:

``` python
app.destroy()
```

This ensures proper cleanup of resources.

------------------------------------------------------------------------

## Current Limitations

At this stage, GUI tests only cover basic functionality.

They do not yet include: - Button interactions\
- File selection\
- Event-driven behaviour\
- Full pipeline integration

------------------------------------------------------------------------

## Summary

The testing setup: - Uses automated tools (pytest, ruff, CI)\
- Handles GUI limitations in CI environments\
- Ensures stable and reliable testing\
- Requires local testing for full GUI validation
