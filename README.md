# 2D Isometric Grass World Game

A 2D isometric world with grass terrain and random environmental sprites. Pan around a 256x256 tile map using WASD controls.

## Features

- 🌱 256x256 tile isometric grass map
- 🎨 Organic grass texture blending (overlapping for seamless look)
- 🌿 Random environmental sprites distributed across the map
- 🎮 WASD camera panning controls
- 🗺️ Minimap in top-right corner
- ⚡ Optimized rendering (only visible tiles)

## Setup

1. Install dependencies:
```bash
npm install
```

2. Add your textures:
   - Place your grass texture as `static/textures/grass.png`
   - Place your water texture as `static/textures/water.png` (512x512 with 150px grass edges)
   - Place environment sprites in `static/environment/` folder

3. Run the development server:
```bash
npm run dev
```

4. Open your browser to the URL shown (usually http://localhost:5173)

## Controls

- **W** - Pan camera up
- **A** - Pan camera left  
- **S** - Pan camera down
- **D** - Pan camera right

## Texture Requirements

### Grass Texture (`static/textures/grass.png`)
- Any size (will be scaled to fit tiles)
- Doesn't need to be perfectly seamless - the blending algorithm handles it!

### Water Texture (`static/textures/water.png`)
- Must be exactly 512x512 pixels
- Outer 150px on all sides should be grass/ground texture
- Inner 212x212 pixels should be pure water
- The game automatically clips different regions to create shorelines

### Environment Sprites (`static/environment/`)
- PNG format with transparency recommended
- Any size (automatically scaled)
- The game looks for these files:
  - plant1.png, plant2.png, plant3.png
  - rock1.png, rock2.png
  - tree1.png, tree2.png
- Add more by editing the `envFiles` array in `IsometricGame.svelte`

## Customization

Edit `src/lib/components/IsometricGame.svelte` to:
- Change map size: Modify `MAP_SIZE` constant
- Adjust tile dimensions: Modify `TILE_WIDTH` and `TILE_HEIGHT`
- Change environment density: Modify `numObjects` in `generateEnvironmentObjects()`
- Adjust camera speed: Modify `CAMERA_SPEED`
- Add more sprite types: Add to `envFiles` array

## How It Works

The grass texture is rendered with:
1. **Pseudo-random offsets** - Each tile samples a different part of the texture based on its position
2. **Overlay blending** - Subtle gradient overlay creates organic variation
3. **Isometric clipping** - Each tile is clipped to a diamond shape for proper isometric look

Environment objects are:
- Randomly positioned across the map at initialization
- Sorted by depth (x+y) for proper rendering order
- Only rendered when in viewport for performance

Enjoy exploring your isometric grass world! 🌍

