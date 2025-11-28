# Bomberman

A recreation of the classic Bomberman game built with C++ and Raylib.

## About

This project is a 3D Bomberman game featuring multiplayer support, AI opponents, and classic gameplay mechanics. Players navigate a grid-based map, place bombs to destroy obstacles and opponents, and collect power-ups to gain advantages.

## Features

- Local multiplayer support
- AI opponents with pathfinding and bomb avoidance
- Power-ups: increased bomb range, bomb count, and movement speed
- Destructible environment with hidden power-ups
- Save and load game functionality
- Gamepad and keyboard support
- Multiple character skins and animations

## Requirements

- C++20 compatible compiler
- CMake 3.17+
- Raylib library

## Build

```bash
mkdir build && cd build
cmake ..
make
```

## Run

```bash
./bomberman
```

## Controls

| Action      | Keyboard    | Gamepad       |
|-------------|-------------|---------------|
| Move        | Arrow keys  | D-pad / Stick |
| Place bomb  | Space       | A button      |

## Project Structure

```
bomberman/
├── src/           # Source files
│   ├── Entity/    # Player and AI logic
│   ├── graphical/ # Rendering and input
│   └── scenes/    # Game scenes (menu, game, pause)
├── include/       # Header files
├── assets/        # Models, textures, sounds, music
└── cmake/         # CMake modules
```

## Technologies

- **Language:** C++20
- **Graphics:** Raylib
- **Build System:** CMake
