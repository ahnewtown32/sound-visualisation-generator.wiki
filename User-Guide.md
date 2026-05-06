# Sound Visualisation Generator — User Guide

This guide explains how to use the **Sound Visualisation Generator (SVG)** interface in its current prototype state.

## Project Status

The project is in **early development**.

- The graphical interface is implemented using **CustomTkinter**.
- Most controls currently represent the planned final workflow.
- Core processing features are still under active development.

## Launching the Application

After completing setup, start the app from the project root:

```bash
python3 main.py
```

You should see the current GUI layout and controls.

## What You Can Do Right Now

At this stage, the app is best used to:

- Explore the intended layout and control groups
- Understand the planned end-to-end workflow
- Provide UI/UX feedback before full feature wiring

## Planned Workflow (Target Experience)

Once fully implemented, the expected workflow will be:

1. Select an audio file
2. Adjust visual parameters (for example: scale, speed, detail)
3. Choose a colour mode
4. Preview the generated visual output
5. Generate and save the final video file

## Interface Overview (Prototype)

The current GUI is organized to reflect the final product direction:

- **Input area** for audio file selection
- **Parameter controls** for visual behavior tuning
- **Colour options** for style/mode selection
- **Preview area** (layout placeholder in prototype)
- **Output/export controls** (planned final stage)

> Some controls are visible as part of the design prototype and may not trigger processing yet.

## Known Behavior in Prototype Mode

- The app window and controls load successfully.
- Interaction may be limited to UI-only behavior.
- No final MP4 (or equivalent) output is expected yet.

## Troubleshooting

If the app does not launch:

1. Confirm dependencies are installed.
2. Ensure your virtual environment is activated.
3. Run from the repository root directory.
4. Re-run:

```bash
python3 main.py
```

If setup issues persist, open an issue and include:

- Your operating system
- Python version
- Terminal error output

## Feedback and Contribution

This phase is ideal for design feedback.

Helpful feedback includes:

- Control naming clarity
- Layout and usability suggestions
- Expected defaults for visual parameters
- Missing workflow steps

For contribution details, see `CONTRIBUTING.md`.
