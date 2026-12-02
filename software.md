---
title: Software
---

# Software

I develop and contribute to a range of software tools for astrophysical research, from large-scale simulation codes to specialized Python packages. Below are some of my key projects and contributions.

## Major Simulation Codes

### SWIFT

[SWIFT](https://www.swiftsim.com/) (SPH With Inter-dependent Fine-grained Tasking) is a state-of-the-art open-source cosmological hydrodynamics simulation code designed to run efficiently on modern high-performance computing architectures. I am a core maintainer and lead the development of the zoom simulation framework.

**Website:** [https://www.swiftsim.com/](https://www.swiftsim.com/)
**Repository:** [https://gitlab.cosma.dur.ac.uk/swift/swiftsim](https://gitlab.cosma.dur.ac.uk/swift/swiftsim)

### SWIFT Tooling

I also maintain a set of tools that make SWIFT easier to run and to show off:

- [**swiftsim-cli**](https://github.com/WillJRoper/swiftsim-cli) - A command-line tool for building, running and analysing SWIFT simulations. It manages any number of independent SWIFT builds, sets up run directories with validated parameter files, generates output-time lists and analyses SWIFT's outputs.
- [**swift-spiral-gen**](https://github.com/WillJRoper/swift-spiral-gen) - Tools for generating SWIFT initial conditions for spiral disc galaxies, with configurable spiral arms, bars and merger configurations.
- [**swiftsim-gui**](https://github.com/WillJRoper/swiftsim-gui) - A GUI for running and interacting with live SWIFT simulations, built for the Goodwood Festival of Speed Future Lab.

## Specialized Tools

### MEGA

[MEGA](https://github.com/WillJRoper/mega) is a highly efficient halo finder and merger graph algorithm I developed for analyzing the outputs of cosmological simulations. It identifies dark matter halos and tracks their formation history through cosmic time with a focus on maintaining continuity across a halos complete evolution.

**Repository:** [https://github.com/WillJRoper/mega](https://github.com/WillJRoper/mega)

### Meshmerizer

[Meshmerizer](https://github.com/WillJRoper/meshmerizer) is a C++ accelerated Python package that converts particle-based simulation outputs into STL meshes for visualisation and 3D printing. It uses adaptive particles-to-mesh surface reconstruction to keep memory footprints small while maximising surface fidelity.

**Documentation:** [https://willjroper.github.io/meshmerizer/](https://willjroper.github.io/meshmerizer/)
**Repository:** [https://github.com/WillJRoper/meshmerizer](https://github.com/WillJRoper/meshmerizer)

### Synterpolate

[Synterpolate](https://github.com/WillJRoper/synterpolate) performs conservative temporal SPH refinement of particle-based simulation snapshots. It resamples star and gas particles to a finer mass resolution while conserving mass exactly and keeping the synthetic particles stable across snapshots.

**Repository:** [https://github.com/WillJRoper/synterpolate](https://github.com/WillJRoper/synterpolate)

### H5nry

[H5nry](https://github.com/WillJRoper/h5nry) (pronounced "Henry") is an AI assistant for investigating HDF5 files in the terminal. It lets you chat with a Large Language Model that can explore file structure, inspect metadata, compute statistics and generate plots, all within configurable memory limits.

**Repository:** [https://github.com/WillJRoper/h5nry](https://github.com/WillJRoper/h5nry)

### N-Body Wars

[N-Body Wars](https://github.com/WillJRoper/nbody-wars) is an educational browser-based Asteroids-like game with real gravitational N-body physics. Every object attracts every other, with a Barnes-Hut C++ engine compiled to WebAssembly.

**Repository:** [https://github.com/WillJRoper/nbody-wars](https://github.com/WillJRoper/nbody-wars)

### GravyLensing

<p align="center">
  <img src="{{ '/pictures/gravylensing_demo.jpeg'  }}" alt="GravyLensing Real-time Demo" width="60%">
</p>

[GravyLensing](https://github.com/WillJRoper/GravyLensing) is a real-time gravitational lensing demonstration application written in C++ that I developed for the Goodwood Festival of Speed Future Lab. The application uses webcam input to detect people and applies FFT-based gravitational lensing effects to background images, creating an interactive experience where visitors can see themselves acting as a gravitational lens, distorting space and bending light around them just like massive objects in the Universe.

**Key Features:**
- Real-time person segmentation using TorchScript models
- FFT-based gravitational lens calculations with FFTW3
- Multi-threaded processing with OpenMP for smooth performance
- Qt6 graphical interface with support for multiple background images

**Repository:** [https://github.com/WillJRoper/GravyLensing](https://github.com/WillJRoper/GravyLensing)

## Python Packages

I maintain several Python packages on PyPI, ranging from astrophysics tools to general-purpose utilities:

### Synthesizer

[**synthesizer**](https://pypi.org/project/cosmos-synthesizer/) - A comprehensive C++ accelerated Python package for creating synthetic observations of the Universe. This tool enables forward modeling of galaxy properties, converting simulation data into observables that can be directly compared with telescope observations.

**Install:** `pip install cosmos-synthesizer`
**PyPI:** [https://pypi.org/project/cosmos-synthesizer/](https://pypi.org/project/cosmos-synthesizer/)
**Project:** [https://synthesizer-project.github.io/](https://synthesizer-project.github.io/)
**Papers:** [Roper et al. (2026, JOSS)](https://doi.org/10.21105/joss.09436) and [Lovell et al. (2025, OJAp)](https://doi.org/10.33232/001c.145766)

Synthesizer sits at the centre of a wider [ecosystem of packages](https://github.com/synthesizer-project) that I help develop, including [synference](https://github.com/synthesizer-project/synference) for flexible SED fitting with simulation-based inference (`pip install synference`).

### h5forest

[**h5forest**](https://pypi.org/project/h5forest/) - An interactive command-line application for exploring HDF5 files in the terminal. Essential for quickly navigating the complex hierarchical structure of simulation output files.

**Install:** `pip install h5forest`
**PyPI:** [https://pypi.org/project/h5forest/](https://pypi.org/project/h5forest/)

### dir-wand

[**dir-wand**](https://pypi.org/project/dir-wand/) - A CLI tool for creating multiple directories from a template automagically. Streamlines project setup and organization.

**Install:** `pip install dir-wand`
**PyPI:** [https://pypi.org/project/dir-wand/](https://pypi.org/project/dir-wand/)

### unknown-pixels

[**unknown-pixels**](https://pypi.org/project/unknown-pixels/) - A creative tool that converts images into Unknown Pleasures-style waveform art, inspired by the iconic Joy Division album cover.

**Install:** `pip install unknown-pixels`
**PyPI:** [https://pypi.org/project/unknown-pixels/](https://pypi.org/project/unknown-pixels/)

## Other Projects

You can find more of my open-source projects and contributions on my [GitHub profile](https://github.com/WillJRoper).

---

_All software is open source and available for use in your own research. If you use any of these tools in your work, please cite the relevant papers and acknowledge the software appropriately._
