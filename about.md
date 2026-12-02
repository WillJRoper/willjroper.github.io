---
title: About Me
---

# About Me

I am a Computational Astrophysicist and Software Developer with a focus on High Performance Computing, Forward Modelling, and Cosmological Simulations. I am currently a Research Software Engineer in the [Oxford Research Software Engineering Group (OxRSE)](https://www.rse.ox.ac.uk/dr-will-roper) at the University of Oxford, where I build and optimise research software across disciplines. I am also a Visiting Researcher at the University of Sussex, where I was previously a Research Fellow in Extragalactic Astronomy, studying how galaxies form and evolve in the early Universe. My research sits at the intersection of cosmological simulations, software development, and observational astronomy, with a particular focus on the first billion years of cosmic history—a period when the Universe's first galaxies were born and shaped the cosmos we see today.

## Research Software Engineering

At OxRSE I apply the same high-performance computing and software engineering skills well beyond astrophysics. Recent projects include:

- **Protein structure prediction at scale**: pushing AlphaFold and OpenFold to very long sequences of more than 5000 tokens, where memory becomes the limiting factor.
- **Colon cancer cell classification**: developing machine learning models that classify colon cancer cells using continual learning.

## Research Interests

### Galaxy Formation and Evolution

My primary research focuses on understanding the physical processes that govern galaxy formation and evolution during the Epoch of Reionisation (z > 5). During this critical period, the first stars and galaxies formed, transforming the Universe from a dark, neutral state into the transparent, ionised environment we observe today. Since these galaxies evolve on distinctly inhuman spatial and temporal scales, I create computational laboratories to study their formation and evolution—cosmological hydrodynamical simulations.

A thread running through all of my work is cost. Compute is the currency of computational astrophysics, and no simulation can have both the resolution to capture the physics inside galaxies and the volume to capture rare objects and robust statistics. Much of what I do is about spending less of that currency: simulating only the parts of the Universe that matter for a given question, and making every step from simulation to synthetic observation as fast as possible.

Key questions I'm working to answer include:

- What are the main drivers of morphological and structural evolution in high-redshift galaxies?
- What role does environment play in shaping high-redshift galaxy properties?
- How do observational uncertainties affect our understanding of early galaxy populations?
- How can we explore the full space of cosmological and galaxy formation models without simulating thousands of universes?

#### FLARES: First Light And Reionisation Epoch Simulations

A cornerstone of my work has centred on [FLARES](https://flaresimulations.github.io/), a suite of cosmological hydrodynamical zoom simulations I co-developed and analysed to probe galaxy formation and evolution at z ≥ 5. FLARES uses a novel approach: rather than simulating a single large volume, we run 40 high-resolution zoom simulations of overdense and underdense regions selected from a large parent volume. Because we know the overdensity of each region from the parent, the regions can be weighted and stitched back together into representative global distribution functions. This technique allows us to capture the full range of cosmic environments while maintaining the resolution needed to model individual galaxies accurately. The FLARES series now runs to more than twenty papers, spanning galaxy sizes, colours, emission lines, dust, quiescent galaxies and supermassive black holes.

#### SWIFT Development and Zoom Simulations

I am a core maintainer of the open-source [SWIFT](https://www.swiftsim.com/) simulation code, which is designed to make the most of modern high-performance computing architectures to run the most efficient and detailed simulations of the Universe. I lead the development of SWIFT's zoom simulation framework, which lets researchers simulate individual galaxies or regions in detail while retaining the influence of the wider cosmological environment, enabling inexpensive exploration of traditionally intractable simulation regimes.

Making zooms cheap takes real work. A small high-resolution region sitting in an enormous low-resolution volume is a hard load-balancing and gravity problem, and recent development has focused on solving it: nested zoom cell grids, a second high-resolution gravity mesh covering the zoom region, and distributed zoom runs that scale across many nodes with full hydrodynamics and galaxy formation physics. Many of these optimisations benefit every SWIFT run, not just zooms.

Beyond this zoom simulation work, I also contribute to the broader SWIFT codebase, helping to further optimise its performance and contribute towards the shaping of future national HPC strategy for astrophysical simulations in the UK.

#### Simulation Ensembles and Emulation

Inferring cosmology and galaxy formation physics from observations needs predictions across thousands of different model universes, far beyond what can be afforded with large periodic simulations. Taking the FLARES idea further, I am part of the TESSERA project, which uses my SWIFT zoom simulation framework to run ensembles of around a thousand zoom simulations spanning both cosmological and galaxy formation parameters, and uses them to train emulators of global distribution functions such as halo mass functions, stellar mass functions and luminosity functions. This delivers gigaparsec-scale statistics for a tiny fraction of the cost of running the equivalent boxes, and pairs naturally with forward modelling so that observables can be emulated directly.

### Software Development

Beyond SWIFT, I'm passionate about developing efficient, user-friendly tools for the astrophysics community. My contributions include:

- I am lead developer of [Synthesizer](https://github.com/synthesizer-project/synthesizer), a C++ accelerated Python package for forward modelling theory into synthetic observations. `Synthesizer` is a fast and flexible tool designed to efficiently vary modelling assumptions while modelling both parametric models and the results of large cosmological simulations.

- I'm the lead developer of [MEGA](https://github.com/WillJRoper/mega), a fast and memory-efficient halo finder and merger graph algorithm designed specifically for zoom simulations. MEGA enables researchers to track the formation history of dark matter halos and their host galaxies across cosmic time, providing crucial insights into how structure forms in the Universe.

- I build tooling around these codes, including [swiftsim-cli](https://github.com/WillJRoper/swiftsim-cli) for building, running and analysing SWIFT simulations, [Meshmerizer](https://github.com/WillJRoper/meshmerizer) for turning particle-based simulations into 3D-printable meshes, and [h5forest](https://github.com/WillJRoper/h5forest) for exploring HDF5 files in the terminal.

- More generally, I maintain several Python packages addressing a range of use cases from CLI utilities to novelty packages. For more details see my [software page](/software.html).

### Forward Modelling and Observational Comparisons

A crucial aspect of my work involves "forward modelling"—taking simulation outputs and generating mock observations that can be directly compared with telescope data. With `Synthesizer`, I translate theoretical predictions into falsifiable uncertainty aware synthetic observations, including:

- Stellar population synthesis with nebular emission
- Dust attenuation and re-emission
- AGN contribution to galaxy SEDs
- Observational selection effects and photometric uncertainties

Every step of a forward model is a modelling choice, and being honest about the uncertainty means varying those choices, which makes speed and flexibility essential. The same machinery also runs in reverse: with [Synference](https://github.com/synthesizer-project/synference) we use `Synthesizer` to power simulation-based inference, fitting galaxy photometry flexibly and quickly.

This work bridges the gap between theory and observation, allowing us to test our galaxy formation models against real observations from a range of facilities, including the Hubble Space Telescope and the James Webb Space Telescope.

## Training and Talks

As part of the OxRSE group I lead training on a wide range of research software topics, helping researchers write better software. Much of this training is delivered through [Gutenberg](https://train.rse.ox.ac.uk/), OxRSE's open training platform. I also run workshops on using SWIFT, including a hands-on introduction to [running zoom simulations](https://github.com/WillJRoper/swift-zoom-workshop).

Recent talks include *Doing Astrophysics As A Cheapskate*, given as a colloquium at Durham ([October 2026](https://willjroper.github.io/DurhamColloquium_10-26_Cheapskate/)) and a seminar at Nottingham ([November 2026](https://willjroper.github.io/NottinghamSeminar_11-18_Cheapskate/)).

## Public Engagement

In addition to research, I am an avid advocate for public engagement and science communication. I regularly participate in outreach activities, including public talks, school visits, and science festivals, to share the excitement of astrophysics with diverse audiences. I am also Chief Technical Officer at [Syzygy Labs](https://syzygy-labs.uk/), where we design and build technical exhibits for science museums, research organisations and companies, using simulations and interactive technology to bring astrophysics to wider audiences. Beyond these activities, I collaborate with a range of companies from CGI studios to XR production companies to produce new and innovative ways to communicate complex scientific concepts to the public. Most recently, I co-led [Universe Makers](https://universemakers.org/) at the Royal Society Summer Science Exhibition 2026, leading the development of its software, and led the Moon Makers exhibit in the Future Lab at the Goodwood Festival of Speed. You can learn more about these projects on my [public engagement page](/public-engagement.html).
