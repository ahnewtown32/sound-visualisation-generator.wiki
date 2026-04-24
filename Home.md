# Welcome to the Sound Visualisation Generator wiki!

A desktop tool that analyses an audio file and produces an **audio-reactive Perlin noise video**, with live controls for mapping bass, mids, and highs to visual parameters.

The project is currently in **early development**. The graphical interface exists as an initial prototype while the core audio analysis and rendering pipeline are being implemented.

***


## Current Interface

![Current GUI](https://github.com/ahnewtown32/sound-visualisation-generator/blob/main/v1-GUI-SVG.png)

The current application launches a **CustomTkinter GUI** that demonstrates the planned controls and layout of the application.

Current interface elements include:

- Audio file selection
- Visual parameter sliders
  - Scale
  - Speed
  - Detail
- Colour modes
  - Blue
  - Purple
  - Grayscale
- Preview window placeholder
- Video generation button

At the moment these controls are **interface placeholders** and do not yet trigger the final visualisation pipeline.


***


## Project Status

The project is currently in the **early prototype stage**.

### Implemented

- Initial project structure (`src/` layout)
- CustomTkinter graphical interface
- Development environment setup script
- Automated tests
- Continuous Integration workflow
- Docker development container

### In Progress

- Audio feature extraction (functional)
- Perlin noise visual generation (in progress)
- Video rendering pipeline (functional for circle animation)

***

## Quick Start

Clone the repository:

```bash
git clone https://github.com/ahnewtown32/sound-visualisation-generator.git
cd sound-visualisation-generator
```

Run the setup script:

```bash
bash scripts/setup.sh
```

Launch the application:

```bash
python3 main.py
```

***

## Documentation

More detailed documentation is available in the following pages:
- [Installation / Setup](https://github.com/ahnewtown32/sound-visualisation-generator/wiki/Installation---Setup)
- [User Guide](https://github.com/ahnewtown32/sound-visualisation-generator/wiki/User-Guide)
- [CI and Testing](https://github.com/ahnewtown32/sound-visualisation-generator/wiki/CI-&-Testing)


## Contributing

Contribution guidelines can be found in the repository's:

[CONTRIBUTING.md](https://github.com/ahnewtown32/sound-visualisation-generator/blob/main/CONTRIBUTING.md)

Please read these guidelines before opening a pull request.


## License
This project is licensed under the GNU General Public License v3.0 (GPL-3.0). - see the [LICENSE](https://github.com/ahnewtown32/sound-visualisation-generator/blob/main/LICENSE) file for details.
