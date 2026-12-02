---
title: Interactive Experiences
---

# Interactive Experiences

Here are some interactive experiences, toys, and tools I've developed for a variety of purposes, from education to entertainment.

## Universe Engine

Run your own simulations in the browser. The Universe Engine lets you hunt for the planetary impact that gave rise to our Earth-Moon system, explore the diversity of galaxies, and tune a universe's fundamental laws to match our own. I led its development for the [Universe Makers](https://universemakers.org/) exhibit at the Royal Society Summer Science Exhibition 2026, and a giant-impact focused version, [MoonEngine](https://github.com/WillJRoper/FOSMoonEngine), powered our Moon formation exhibit in the Future Lab at the Festival of Speed 2026.

**Explore it [here](https://universemakers.org/engine)**

## Festival of Speed Future Lab X Euclid Space Telescope Explorer

This web app allows you to explore the early Euclid imaging we included in the Future Lab at the Festival of Speed 2025. Pan and zoom around giant astronomical images and click through to higher-resolution regions of interest.

**Explore it [here](euclid_fos_viewer/index.html)**

<p align="center">
  <img src="{{ '/pictures/euclid_fos.jpeg'  }}" alt="Euclid at FOS" width="45%">
  <img src="{{ '/pictures/euclid_fos_close_up.jpeg'  }}" alt="Euclid at FOS close up" width="45%">
</p>

## N-Body Wars

An educational Asteroids-like game with real gravitational N-body physics. Every ship, asteroid, bullet and black hole attracts every other, with a Barnes-Hut C++ engine compiled to WebAssembly keeping things fast for 1000+ bodies. Choose between gravitational environments, from an empty void to a dark matter halo, and play solo, co-op or versus.

N-Body Wars is not hosted online yet, but you can build and run it locally from the repository.

**Get it [here](https://github.com/WillJRoper/nbody-wars)**

## GravyLensing

A real-time gravitational lensing demo I developed for the Festival of Speed Future Lab. It uses a webcam to detect people and turns them into gravitational lenses, bending the light of a background image around them just like massive objects in the Universe. GravyLensing is a desktop C++ application, so it needs building from source.

**Get it [here](https://github.com/WillJRoper/GravyLensing)**

<p align="center">
  <img src="{{ '/pictures/gravylensing_demo.jpeg'  }}" alt="GravyLensing Real-time Demo" width="60%">
</p>

## Gravity on the Home Page

The [home page](index.html) of this site is itself a small gravitational N-body simulation. The navigation icons are the particles, and you can add, remove and pause them using the controls at the bottom of the screen.
