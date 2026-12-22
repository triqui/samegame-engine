# SameGame Engine

![license](https://img.shields.io/badge/license-MIT-blue)
![typescript](https://img.shields.io/badge/TypeScript-5.x-blue)
![status](https://img.shields.io/badge/status-active-brightgreen)

SameGame Engine is a headless TypeScript library for SameGame-style puzzles.

It keeps the board and applies the rules of the classic game.
A move removes a group of adjacent tiles with the same value, gravity pulls the remaining tiles down, and empty columns slide together.
The engine leaves drawing and input to you, and it has no runtime dependencies, so any renderer can sit on top of it.

## Features

- Any tile type, through the generic type `T`
- Region detection with a flood fill
- Gravity in four directions (down, up, left and right)
- Normal mode, where empty columns or rows slide together, and endless mode, where empty cells are refilled
- A full record of every move, listing the removed, moved, shifted and spawned tiles

## Demo

The [live demo](https://triqui.github.io/samegame-engine/examples/) runs every example in the browser.
The examples show a basic board, a board with complex tiles, region detection, gravity, board rotation and an endless board.

## Real-world examples

These games run the engine exactly as it is in this repository.
Each one adds its own renderer and its own game rules around it.

### SameGame with Phaser 4

[Play it on itch.io](https://triqui.itch.io/samegame)

A full SameGame with levels, scoring and high-resolution art.
The engine handles the board and returns the list of changes, and Phaser 4 turns them into tweens.

It is built with Phaser 4, TypeScript and Vite.
The full source code is available on the itch.io page, and the tutorial [Phaser 4 HTML5 SameGame powered by SameGame Engine](https://emanueleferonato.com/2026/04/09/phaser-4-html5-samegame-powered-by-samegame-engine-a-headless-typescript-class/) explains how it works.

### SameGame with NacatamalOn

[Play it on itch.io](https://triqui.itch.io/samegamenaca)

The same game with the look of a 1997 console, built with [NacatamalOn](https://nacatamalon.com/), a 2D and 3D web engine inspired by consoles from the SNES to the GameCube.
NacatamalOn renders with WebGPU and falls back to WebGL2.
The game uses palette reduction, ordered dithering and a CRT effect, and every graphic is painted in code.

It is built with NacatamalOn, TypeScript and Vite.
The full source code is available on the itch.io page, and the tutorial [NacatamalOn HTML5 SameGame powered by SameGame Engine](https://emanueleferonato.com/2026/10/20/nacatamalon-html5-samegame-powered-by-samegame-engine-a-headless-typescript-class/) explains how it works.

### Blockarelli with Phaser 4

[Play it on itch.io](https://triqui.itch.io/blockarelli)

A block puzzle on an idea by Tony Pa, where the half of the board you tap decides where the new blocks come from.
It runs the engine in endless mode and calls `setGravity` before every `removeRegion`.
A tap in the top half sets the gravity to `down`, so the new blocks enter from the top.
A tap in the bottom half sets it to `up`, so they enter from the bottom.

Blockarelli asks for groups of three or more tiles, while the engine removes groups of two.
The game checks the size with `getRegion` before calling `removeRegion`, and looks for moves left with `getAllRegions`.

It is built with Phaser 4, TypeScript and Vite.
Its graphics are drawn by code into one texture at startup, and its sounds are synthesized with Web Audio.

## Installation

Clone the repository.

    git clone https://github.com/triqui/samegame-engine.git

You can also copy the two source files into your project.

    src/FloodFill2D.ts
    src/SameGame.ts

To run the examples on your computer you need Node.js 20.19+ or 22.12+.

    npm install
    npm run dev

## Usage

```ts
import { SameGame } from './src/SameGame';

const game = new SameGame<number>(
    8,
    8,
    'down',
    'normal',
    () => Math.floor(Math.random() * 5),
    true
);

const change = game.removeRegion(0, 0);

console.log(change);
```

This creates an 8 by 8 board in normal mode, with gravity pulling down and five tile values.
The last argument makes sure the first board has at least one move.
Then it removes the group in the top left corner and prints what changed.

## Board change model

Every call to `removeRegion` returns a `SameGameBoardChange<T>` object with four arrays.

- `removed` lists the cleared tiles.
- `moved` lists the tiles that fell because of gravity.
- `shifted` lists the tiles of the columns or rows that slid together.
- `spawned` lists the new tiles of endless mode.

The phases happen in this order, and each one starts from the board left by the one before.
Animate them in sequence, because a tile can first fall with gravity and then slide with its column.

## API overview

### Constructor

    new SameGame<T>(rows, cols, gravity, mode, generator, ensurePlayable?, comparator?)

### Board

    getGrid()
    getTile(row, col)
    getAllTiles()
    setTile(row, col, value)
    randomize(generator)
    generatePlayableBoard(generator)

### Gameplay

    getRegion(row, col)
    getAllRegions()
    getLargestRegion()
    removeRegion(row, col)
    hasMoves()

### Game state

    getBoardStats()

### Configuration

    setGravity(gravity, instantApply?)
    getGravity()
    setMode(mode)
    getMode()

### Board manipulation

    rotateClockwise()
    rotateCounterClockwise()

## Types

### SameGameGravity

    'down' | 'up' | 'left' | 'right'

### SameGameMode

    'normal' | 'endless'

### SameGamePosition

    { row, col }

### SameGameBoardStats

    { tiles, empty, regions, largestRegion }

### SameGameBoardChange<T>

    { removed, moved, shifted, spawned }

## Design goals

- The same board and the same moves always give the same result.
- The engine knows nothing about the screen, so it works with the DOM, Canvas, Phaser, NacatamalOn, React or any other renderer.
- The same core logic serves one game after another.

## Project structure

    src/        engine core
    examples/   interactive demos
    docs/       built demos, served by GitHub Pages
    public/     static files copied into docs/ at build time

## For AI agents

The repository includes files that help AI coding agents work on the engine or add it to a game.

- [AGENTS.md](AGENTS.md) describes the project layout, the commands, the contribution rules, the exact engine semantics and the recommended way to connect a renderer. Agents that follow the AGENTS.md convention read it automatically.
- [CLAUDE.md](CLAUDE.md) imports AGENTS.md for Claude Code.
- [llms.txt](https://triqui.github.io/samegame-engine/llms.txt) is a short index of the documentation, source files and examples, written for language models.

If you ask an assistant to add this engine to your project, point it to AGENTS.md or llms.txt.

## License

MIT License. See the [LICENSE](LICENSE) file for details.
