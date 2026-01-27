# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build and Run Commands

```bash
# Run directly
go run main.go

# Build and run executable
go build
./go-snake
```

No tests exist in this codebase.

## Controls

- Arrow keys: Move snake
- Space: Restart after game over
- Escape: Quit

## Architecture

This is a Snake game built with Go and the Ebiten game engine. The entire game is contained in a single file (`main.go`).

### Core Structure

- **Game struct**: Implements Ebiten's `Game` interface with `Update()`, `Draw()`, and `Layout()` methods
- **Coord struct**: Simple X/Y integer coordinate for grid positions

### Rendering Pipeline

Uses a pixel-buffer pattern:
1. Renders to a low-resolution offscreen buffer (`gameImage`: 75x50 pixels)
2. Scales up 8x for display (final window: 600x400 pixels)

### Embedded Fonts

The `fonts/` package contains embedded font data (ZxSpectrum7 retro font) as Go source files - these are generated data, not meant for manual editing.

### Key Constants

- Grid size: 75x50 cells
- Pixel scale: 8x
- Game speed: 20 TPS (ticks per second)
