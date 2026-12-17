# Asteroids

A 2D arcade-style Asteroids game developed in **Python** using **Pygame**. The project recreates the core mechanics of the classic arcade game, featuring player movement, asteroid spawning, projectile-based combat, and asteroid fragmentation.

![Python](https://img.shields.io/badge/Python-3.13+-3776AB?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2.6.1-00A000)
![Status](https://img.shields.io/badge/Status-In%20Development-orange)

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Controls](#controls)
- [Technology Stack](#technology-stack)
- [Installation](#installation)
- [Project Structure](#project-structure)
- [Screenshots](#screenshots)

## Overview

The objective is to control a spaceship, navigate through an asteroid field, and destroy incoming asteroids using projectiles.

The game is built around an object-oriented structure, with separate classes responsible for the player, asteroids, projectiles, and asteroid spawning. Pygame sprite groups manage game objects, while delta-time-based updates ensure consistent movement.

## Features

- **Player Movement:** Directional movement and rotation using keyboard input.
- **Projectile System:** Shoot projectiles with a configurable firing cooldown.
- **Dynamic Asteroid Spawning:** Asteroids spawn randomly along the screen boundaries.
- **Asteroid Fragmentation:** Larger asteroids split into smaller objects when destroyed.
- **Collision Detection:** Detects collisions between the player, projectiles, and asteroids.
- **Frame-rate Management:** Delta-time-based movement updates with a 60 FPS target.
- **Event Logging:** Tracks selected gameplay events and game state.

## Controls

| Key | Action |
|---|---|
| W | Move forward |
| S | Move backward |
| A | Rotate left |
| D | Rotate right |
| SPACE | Shoot |

## Technology Stack

- **Python 3.13+** – Core programming language.
- **Pygame 2.6.1** – Game development, rendering, input handling, and sprite management.
- **uv** – Python dependency and project management.

## Installation

### Prerequisites

- Python 3.13 or newer.
- [uv](https://docs.astral.sh/uv/) package manager.

### Setup

1. Clone the repository:

   ```bash
   git clone https://github.com/Rubic31/asteroids.git
   cd asteroids
   ```

2. Install project dependencies:

   ```bash
   uv sync
   ```

3. Launch the game:

   ```bash
   uv run python main.py
   ```

## Project Structure

```text
asteroids/
│
├── assets/
│   ├── gameplay.png  # Gameplay screenshot
│   └── gameplay.gif  # Gameplay animation
|
├── asteroid.py       # Asteroid behaviour and fragmentation
├── asteroidfield.py  # Asteroid spawning and movement
├── circleshape.py    # Base class for circular game objects
├── constants.py      # Game configuration and constants
├── logger.py         # Gameplay event and state logging
├── main.py           # Main game loop and initialization
├── player.py         # Player movement and shooting
├── shot.py           # Projectile behaviour
│
├── pyproject.toml    # Project configuration and dependencies
├── uv.lock           # Locked dependency versions
└── README.md
```

## Gameplay

### Screenshot

![Asteroids Gameplay](assets/gameplay.png)

### Gameplay Demo

![Asteroids Gameplay Demo](assets/gameplay.gif)


## Acknowledgements

Developed as part of the [Boot.dev Asteroids course](https://www.boot.dev/), with additional personal implementation and project customization.

