# Miniflow design document

(wip)

# Overview

Miniflow is a minimal 2D game engine written in C and C++ to power our university project. In this document we'll go over the general architecture of the engine, the logical pipeline and basic concepts of the engine.

## Goals

Miniflow is meant to be a very simple game engine. Hence the goals are as following:

* Simplicity (no over-engineering)
* Non-blocking behavior
   * Separate input, logic and render handlers
* Data-oriented design
* Exclusively 2D (3D rendering of 2D things permitted)

## Non-Goals

While the goals of the project are important, it's also important to understand what Miniflow *is not*.

**Miniflow is not...**
* ...designed for programmer comfort
* ...designed to power any game other than the RPG project
* ...designed to have any kind of level editor

# Basic structure

The engine is split from the main game code in order to facilitate code organization and to make it easier to write interoperable C/C++ code. The engine is written in C, while the game itself and its logic is written in C++.

The reason for such a split is that the simplicity of C makes it harder to make naive mistakes in the threading and rendering code, and allows for better performing things to be developed.

C++ will be used for the game itself for its inheritance, however by design `dynamic dispatch` (the `virtual` methods) should be avoided in loops of any kind. Dynamic dispatch by itself is fine, but only if used sparingly and not in hot code. This means that the rendering and logic methods must use `static dispatch`.

## Folder structure

### Code paths

Path | Purpose
--- | ---
`src/` | All C/C++ source code
`src/engine/` | Engine code (C executable)
`src/engine/input/` | Handling of I/O (keyboard, mouse, files, etc)
`src/engine/render/` | Raylib wrappers for game object rendering
`src/engine/logic/` | Bootstrap structure for logic processing
`src/engine/state/` | Game state, logic state, render state
`src/engine/main.c` | Entry point
`src/engine/platform.h / .c` | Platform-specific wrappers for cross-platform development
`src/game/` | Game logic and code (C++ staticlib)
`src/game/game.h / .cpp` | Static library exports for the game hooks

### Asset paths

Path | Purpose
--- | ---
`assets/` | All asset files
`assets/dialogues/` | Dialogue tree files
`assets/sprites/` | Sprite/2D image files
`assets/sounds/` | Sounds/Audio files
`levels/` | Room and level files

### Other paths

Path | Purpose
--- | ---
`_build/` | Build output
`vendor/` | Third-party libraries

# Engine

(info about engine design here)

# Game

(info about game structure and design here)
