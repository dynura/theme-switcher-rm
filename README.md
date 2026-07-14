# Theme Switcher Console
This repository contains my completed solution to the [Theme Switcher with CSS Variables](https://roadmap.sh/projects/theme-switcher) challenge on roadmap.sh.

## Project Details
The objective of this project is to formulate a refined theme swapping mechanism using a centralized design token layer to handle global variables (`--color-bg`, `--color-surface`, `--color-text`, etc.) across multiple UI profiles, triggered securely without depending on scripts or third-party interaction nodes.

## Requirements Met
- **No JavaScript State Engine**: Relies exclusively on native CSS parent relational targeting (`:has()`) combined with standard semantic HTML radio input structures (`input[type="radio"]:checked`).
- **Unified Design Token System**: Declares an identical variables matrix signature across every single theme configuration layer to prevent undefined styling fallbacks or layout breaks.
- **Three Custom Visual Profiles**:
    - **Light Mode (Default)**: Crisp, high-contrast monochrome light system console.
    - **Dark Mode**: Deep, low-fatigue pitch-black terminal layout.
    - **Retro**: A dedicated custom theme featuring classic high-tactile phosphor amber tones layered over deep copper-charcoal geometry.
- **Single Component Architecture**: The style variations dynamically alter a single shared preview card component containing a heading, a body text description paragraph, and an action button without cloning markup or hardcoding visual variants.
- **Keyboard & Control Accessibility**: The theme row indicators remain fully focusable via standard browser tab indexes, allowing keyboard operators to cycle selections cleanly using standard arrow controls.

## Setup & Preview
To preview this project locally:
- Clone this repository to your local machine.
- Open index.html directly inside any modern web browser.