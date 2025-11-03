<script lang="ts">
  import { onMount } from 'svelte';

  let canvas: HTMLCanvasElement;
  let ctx: CanvasRenderingContext2D;
  
  // Map settings
  const MAP_SIZE = 256;
  // Base tile size (unscaled). These represent the pixel size of a tile at scale=1.
  const BASE_TILE_WIDTH = 512; // full diamond width
  const BASE_TILE_HEIGHT = 512; // full diamond height

  // Global tile scale factor (you mentioned you set a "tile scale down factor").
  // Make this an exported prop so you can set it from the parent when instantiating the component.
  export let tileScale = 0.3; // default: scaled down so you see more tiles
  
  // Grass desaturation factor (0 = fully saturated, 1 = fully desaturated/grayscale)
  export let grassDesaturation = 0.2; // default: slightly desaturated

  // Environment generation controls
  // Objects per 100 tiles (e.g., 1.2 ≈ 786 objects on a 256x256 map)
  export let envDensityPer100Tiles = 1.2;
  // Optional explicit occurrence range; if both provided, overrides density
  export let envCountMin: number | null = null;
  export let envCountMax: number | null = null;
  // Per-instance random scale range
  export let envScaleMin = 0.5;
  export let envScaleMax = 1.0;

  // Accessor helpers for actual tile size used everywhere
  function TILE_WIDTH() {
    return BASE_TILE_WIDTH * tileScale;
  }
  function TILE_HEIGHT() {
    return BASE_TILE_HEIGHT * tileScale;
  }
  
  // Camera position
  let cameraX = 0;
  let cameraY = 0;
  const CAMERA_SPEED = 5;
  
  // Keyboard state
  let keys: Record<string, boolean> = {};
  
  // Textures
  let grassTexture: HTMLImageElement;
  let desaturatedGrassTexture: HTMLImageElement;
  let waterTexture: HTMLImageElement;
  
  // Pre-generated water tile variants
  let waterTileVariants: {
    full: HTMLCanvasElement;      // 4 edges (all water neighbors)
    threeEdge: HTMLCanvasElement;  // 3 edges (one grass edge)
    twoEdge: HTMLCanvasElement;    // 2 edges corner (two adjacent grass edges)
    oneEdge: HTMLCanvasElement;    // 1 edge (three grass edges)
  };

  // Per-asset sprite type and file-entry type, allowing per-asset scale and density
  type EnvSprite = {
    img: HTMLImageElement;
    baseScale: number;
    minScale?: number;
    maxScale?: number;
    densityPer100Tiles?: number;
    countMin?: number;
    countMax?: number;
  };

  type EnvFileEntry = {
    src: string;
    baseScale: number;
    minScale?: number;
    maxScale?: number;
    densityPer100Tiles?: number;
    countMin?: number;
    countMax?: number;
  };

  let environmentSprites: EnvSprite[] = [];
  let texturesLoaded = false;
  
  // Environment objects with random positions
  let environmentObjects: Array<{
    x: number;
    y: number;
    sprite: number;
    scale: number;
  }> = [];
  
  // Tile map: 0 = grass, 1 = water
  let tileMap: number[][] = [];
  
  // Water tile configuration
  const WATER_EDGE_SIZE = 200; // pixels of grass on edges
  const WATER_INNER_SIZE = 512 - 2 * WATER_EDGE_SIZE; // 212px of pure water in center
  
  // Convert world coordinates to isometric screen coordinates
  function worldToIso(x: number, y: number) {
    const w = TILE_WIDTH();
    const h = TILE_HEIGHT();
    return {
      x: (x - y) * (w / 2),
      y: (x + y) * (h / 2)
    };
  }
  
  // Generate tile map with water bodies
  function generateTileMap() {
    tileMap = [];
    for (let y = 0; y < MAP_SIZE; y++) {
      tileMap[y] = [];
      for (let x = 0; x < MAP_SIZE; x++) {
        tileMap[y][x] = 0; // Initialize all as grass first
      }
    }
    
    // Now add water bodies
    for (let y = 0; y < MAP_SIZE; y++) {
      for (let x = 0; x < MAP_SIZE; x++) {
        // Create some water bodies (lakes, ponds)
        const centerX = MAP_SIZE / 2;
        const centerY = MAP_SIZE / 2;
        const distFromCenter = Math.sqrt((x - centerX) ** 2 + (y - centerY) ** 2);
        
        // Large lake in center
        if (distFromCenter < 30) {
          tileMap[y][x] = 1; // water
        }
        // Small ponds scattered around
        else if (Math.random() < 0.02 && distFromCenter > 50) {
          // Create small pond clusters
          for (let dy = -2; dy <= 2; dy++) {
            for (let dx = -2; dx <= 2; dx++) {
              const nx = x + dx;
              const ny = y + dy;
              if (nx >= 0 && nx < MAP_SIZE && ny >= 0 && ny < MAP_SIZE) {
                const dist = Math.sqrt(dx * dx + dy * dy);
                if (dist <= 2 && Math.random() < 0.7) {
                  tileMap[ny][nx] = 1;
                }
              }
            }
          }
          tileMap[y][x] = 1; // water
        }
      }
    }
  }
  
  // Get water tile clipping and rotation based on neighboring tiles
  function getWaterTileInfo(x: number, y: number): { variant: 'full' | 'threeEdge' | 'twoEdge' | 'oneEdge', rotation: number } {
    const isWater = (tx: number, ty: number) => {
      if (tx < 0 || tx >= MAP_SIZE || ty < 0 || ty >= MAP_SIZE) return false;
      return tileMap[ty]?.[tx] === 1;
    };
    
    // Check all 4 neighbors (in isometric grid terms)
    const up = isWater(x, y - 1);
    const down = isWater(x, y + 1);
    const left = isWater(x - 1, y);
    const right = isWater(x + 1, y);
    
    const waterNeighborCount = [up, down, left, right].filter(Boolean).length;
    
    // Determine variant and rotation
    // Rotation is in 90-degree increments (0, 90, 180, 270)
    // We rotate so the grass edge(s) face the appropriate direction
    
    if (waterNeighborCount === 4) {
      return { variant: 'full', rotation: 0 };
    } else if (waterNeighborCount === 3) {
      // One grass edge - rotate so grass edge faces the non-water neighbor
      if (!up) return { variant: 'threeEdge', rotation: 0 };    // grass at top
      if (!right) return { variant: 'threeEdge', rotation: 90 }; // grass at right
      if (!down) return { variant: 'threeEdge', rotation: 180 }; // grass at bottom
      if (!left) return { variant: 'threeEdge', rotation: 270 }; // grass at left
    } else if (waterNeighborCount === 2) {
      // Two grass edges - could be corner (adjacent) or opposite sides
      // For corner: rotate so grass edges are at the correct corners
      if (!up && !right) return { variant: 'twoEdge', rotation: 0 };   // grass at top and right
      if (!right && !down) return { variant: 'twoEdge', rotation: 90 }; // grass at right and bottom
      if (!down && !left) return { variant: 'twoEdge', rotation: 180 }; // grass at bottom and left
      if (!left && !up) return { variant: 'twoEdge', rotation: 270 };   // grass at left and top
      
      // Opposite sides (strait) - use twoEdge variant but different rotation
      if (!up && !down) return { variant: 'twoEdge', rotation: 0 };   // grass at top and bottom
      if (!left && !right) return { variant: 'twoEdge', rotation: 90 }; // grass at left and right
    } else if (waterNeighborCount === 1) {
      // Three grass edges - rotate so water edge faces the water neighbor
      if (up) return { variant: 'oneEdge', rotation: 180 };   // water at top, grass at other 3
      if (right) return { variant: 'oneEdge', rotation: 270 }; // water at right, grass at other 3
      if (down) return { variant: 'oneEdge', rotation: 0 };   // water at bottom, grass at other 3
      if (left) return { variant: 'oneEdge', rotation: 90 };   // water at left, grass at other 3
    } else {
      // No water neighbors (isolated water tile)
      return { variant: 'oneEdge', rotation: 0 };
    }
    
    return { variant: 'full', rotation: 0 };
  }
  
  // Generate pre-clipped water tile variants
  async function generateWaterTileVariants(): Promise<void> {
    const createVariant = (clipTop: boolean, clipRight: boolean, clipBottom: boolean, clipLeft: boolean): HTMLCanvasElement => {
      const canvas = document.createElement('canvas');
      canvas.width = 512;
      canvas.height = 512;
      const ctx = canvas.getContext('2d')!;
      
      // Calculate clipping region
      let clipX = clipLeft ? WATER_EDGE_SIZE : 0;
      let clipY = clipTop ? WATER_EDGE_SIZE : 0;
      let clipWidth = 512 - (clipLeft ? WATER_EDGE_SIZE : 0) - (clipRight ? WATER_EDGE_SIZE : 0);
      let clipHeight = 512 - (clipTop ? WATER_EDGE_SIZE : 0) - (clipBottom ? WATER_EDGE_SIZE : 0);
      
      // Draw the clipped portion of the water texture
      ctx.drawImage(
        waterTexture,
        clipX, clipY, clipWidth, clipHeight,
        clipX, clipY, clipWidth, clipHeight
      );
      
      return canvas;
    };
    
    waterTileVariants = {
      full: createVariant(true, true, true, true),        // All edges clipped (pure water)
      threeEdge: createVariant(true, true, true, false),  // Top, right, bottom clipped (grass on left)
      twoEdge: createVariant(true, true, false, false),   // Top, right clipped (grass on bottom, left)
      oneEdge: createVariant(true, false, false, false)   // Only top clipped (grass on right, bottom, left)
    };
  }
  
  // Create a pre-desaturated version of the grass texture for performance
  async function createDesaturatedGrassTexture(originalTexture: HTMLImageElement): Promise<HTMLImageElement> {
    return new Promise((resolve) => {
      const canvas = document.createElement('canvas');
      const ctx = canvas.getContext('2d')!;
      canvas.width = originalTexture.width;
      canvas.height = originalTexture.height;
      
      ctx.drawImage(originalTexture, 0, 0);
      const imageData = ctx.getImageData(0, 0, canvas.width, canvas.height);
      const data = imageData.data;
      
      for (let i = 0; i < data.length; i += 4) {
        const r = data[i];
        const g = data[i + 1];
        const b = data[i + 2];
        
        // Convert to grayscale
        const gray = r * 0.299 + g * 0.587 + b * 0.114;
        
        // Blend between original color and grayscale
        data[i] = r * (1 - grassDesaturation) + gray * grassDesaturation;
        data[i + 1] = g * (1 - grassDesaturation) + gray * grassDesaturation;
        data[i + 2] = b * (1 - grassDesaturation) + gray * grassDesaturation;
      }
      
      ctx.putImageData(imageData, 0, 0);
      
      const desaturatedImg = new Image();
      desaturatedImg.onload = () => resolve(desaturatedImg);
      desaturatedImg.src = canvas.toDataURL();
    });
  }
  
  // Load all textures
  async function loadTextures() {
    try {
      // Load grass texture
      grassTexture = new Image();
      grassTexture.src = '/textures/grass.png';
      await grassTexture.decode();
      
      // Create desaturated version of grass texture
      desaturatedGrassTexture = await createDesaturatedGrassTexture(grassTexture);
      
      // Load water texture
      waterTexture = new Image();
      waterTexture.src = '/textures/water.png';
      await waterTexture.decode();
      
      // Generate pre-clipped water tile variants
      await generateWaterTileVariants();
      
      // Generate tile map with some water bodies
      generateTileMap();
      
      // Load environment sprites
      // List of environment files with a per-file base scale factor. Adjust these
      // numbers to make particular sprites larger or smaller relative to tile size.
      const envFiles: EnvFileEntry[] = [
        // Define per-asset baseScale, per-instance scale range (minScale..maxScale), and per-asset density per 100 tiles
        { src: '/environment/plant1.png', baseScale: 1,    minScale: 0.6,  maxScale: 2, densityPer100Tiles: 50 },
        { src: '/environment/plant2.png', baseScale: 2,    minScale: 0.5,  maxScale: 1.2, densityPer100Tiles: 20 },
        { src: '/environment/plant3.png', baseScale: 0.35, minScale: 0.8,  maxScale: 1.5, densityPer100Tiles: 100},
        { src: '/environment/rock1.png',  baseScale: 1.2,  minScale: 0.7,  maxScale: 1.3, densityPer100Tiles: 5 },
        { src: '/environment/rock2.png',  baseScale: 3,    minScale: 0.35, maxScale: 0.8, densityPer100Tiles: 0.10 },
        { src: '/environment/tree1.png',  baseScale: 1.0,  minScale: 0.8,  maxScale: 1.6, densityPer100Tiles: 0.05 },
        { src: '/environment/tree2.png',  baseScale: 1.2,  minScale: 0.9,  maxScale: 1.7, densityPer100Tiles: 0.05 },
      ];
      
  // store sprites with optional per-asset scale range/density
  const loadedSprites: EnvSprite[] = [];
      
      for (const entry of envFiles) {
        try {
          const img = new Image();
          img.src = entry.src;
          await img.decode();
          loadedSprites.push({ img, baseScale: entry.baseScale ?? 1, minScale: entry.minScale, maxScale: entry.maxScale, densityPer100Tiles: entry.densityPer100Tiles, countMin: entry.countMin, countMax: entry.countMax });
        } catch (e) {
          console.warn(`Could not load ${entry.src}`);
        }
      }

      // finalize sprites
      environmentSprites = loadedSprites;
      
      // Generate random environment objects
      generateEnvironmentObjects();
      
      texturesLoaded = true;
    } catch (error) {
      console.error('Error loading textures:', error);
      texturesLoaded = true; // Continue anyway
    }
  }
  
  // Generate random environment objects across the map
  function generateEnvironmentObjects() {
    if (environmentSprites.length === 0) return;

    const areaTiles = MAP_SIZE * MAP_SIZE;
    environmentObjects = [];

    for (let spriteIndex = 0; spriteIndex < environmentSprites.length; spriteIndex++) {
      const entry = environmentSprites[spriteIndex];

      // Determine count for this specific asset: prefer per-asset explicit count, then per-asset density, then global density
      let count: number;
      if (entry.countMin != null && entry.countMax != null && entry.countMax >= entry.countMin) {
        const min = Math.max(0, Math.floor(entry.countMin));
        const max = Math.max(min, Math.floor(entry.countMax));
        count = Math.floor(min + Math.random() * (max - min + 1));
      } else {
        const density = entry.densityPer100Tiles ?? envDensityPer100Tiles;
        count = Math.floor((areaTiles / 100) * density);
      }

      // Global fallback scale range
      const globalMin = Math.max(0.05, Math.min(envScaleMin, envScaleMax));
      const globalMax = Math.max(0.05, Math.max(envScaleMin, envScaleMax));
      const sMin = entry.minScale ?? globalMin;
      const sMax = entry.maxScale ?? globalMax;

      for (let i = 0; i < count; i++) {
        // Try to place on grass (avoid water) with a few attempts
        let x = 0, y = 0;
        for (let tries = 0; tries < 10; tries++) {
          x = Math.random() * MAP_SIZE;
          y = Math.random() * MAP_SIZE;
          const tx = Math.floor(x);
          const ty = Math.floor(y);
          if (tileMap[ty]?.[tx] === 0) break;
        }

        const scale = sMin + Math.random() * Math.max(0, (sMax - sMin));

        environmentObjects.push({
          x,
          y,
          sprite: spriteIndex,
          scale
        });
      }
    }

    // Sort by depth (y + x) for proper rendering order
    environmentObjects.sort((a, b) => (a.x + a.y) - (b.x + b.y));
  }

  // Regenerate environment when control props change (after textures load)
  $: if (texturesLoaded) {
    // Establish reactive deps
    void envDensityPer100Tiles;
    void envScaleMin;
    void envScaleMax;
    void envCountMin;
    void envCountMax;
    generateEnvironmentObjects();
  }
  
  // Draw a tile (grass or water) with blending
  function drawTile(x: number, y: number) {
    if (!grassTexture.complete || !desaturatedGrassTexture?.complete || !waterTexture?.complete) return;
    const w = TILE_WIDTH();
    const h = TILE_HEIGHT();

    const iso = worldToIso(x, y);
    const screenX = iso.x - cameraX + canvas.width / 2;
    const screenY = iso.y - cameraY + canvas.height / 2;

    // Skip if outside viewport (use scaled sizes)
    if (screenX < -w || screenX > canvas.width + w ||
        screenY < -h * 2 || screenY > canvas.height + h * 2) {
      return;
    }

    const isWater = tileMap[y][x] === 1;

    // Always draw grass tile first
    ctx.save();

    // Create diamond/rhombus shape for isometric tile
    ctx.beginPath();
    ctx.moveTo(screenX, screenY);
    ctx.lineTo(screenX + w / 2, screenY + h / 2);
    ctx.lineTo(screenX, screenY + h);
    ctx.lineTo(screenX - w / 2, screenY + h / 2);
    ctx.closePath();
    ctx.clip();

    // Use pseudo-random offset based on tile position for seamless variation
    const offsetX = ((x * 7 + y * 13) % grassTexture.width);
    const offsetY = ((x * 11 + y * 17) % grassTexture.height);

    // Draw pre-desaturated grass texture with offset
    ctx.drawImage(
      desaturatedGrassTexture,
      offsetX, offsetY,
      BASE_TILE_WIDTH, BASE_TILE_HEIGHT,
      screenX - w / 2, screenY,
      w, h
    );

    // Add subtle blending overlay for organic look on grass
    const blendIntensity = 0.25;
    ctx.globalCompositeOperation = 'overlay';
    ctx.globalAlpha = blendIntensity;

    // Create gradient for blending
    const gradient = ctx.createRadialGradient(
      screenX, screenY + h / 2,
      0,
      screenX, screenY + h / 2,
      w / 2
    );
    gradient.addColorStop(0, '#88cc88');
    gradient.addColorStop(1, '#669966');
    ctx.fillStyle = gradient;
    ctx.fill();

    ctx.restore();
    
    // If this is a water tile, draw the water variant on top
    if (isWater && waterTileVariants) {
      const { variant, rotation } = getWaterTileInfo(x, y);
      const waterCanvas = waterTileVariants[variant];
      
      if (waterCanvas) {
        ctx.save();
        
        // Create diamond clipping for water
        ctx.beginPath();
        ctx.moveTo(screenX, screenY);
        ctx.lineTo(screenX + w / 2, screenY + h / 2);
        ctx.lineTo(screenX, screenY + h);
        ctx.lineTo(screenX - w / 2, screenY + h / 2);
        ctx.closePath();
        ctx.clip();
        
        // Move to the center of where the tile should be drawn
        const centerY = screenY + h / 2;
        ctx.translate(screenX, centerY);
        
        // Apply rotation for proper grass edge orientation
        const rotationRad = (rotation * Math.PI) / 180;
        ctx.rotate(rotationRad);
        
        // Rotate 45 degrees for isometric view
        ctx.rotate(Math.PI / 4);
        
        // Draw the pre-generated water variant
        const scaleFactor = (w * Math.SQRT2) / 512;
        const drawWidth = 512 * scaleFactor;
        const drawHeight = 512 * scaleFactor;
        
        ctx.drawImage(
          waterCanvas,
          -drawWidth / 2, -drawHeight / 2,
          drawWidth, drawHeight
        );
        
        ctx.restore();
      }
    }
  }
  
  // Draw an environment object
  function drawEnvironmentObject(obj: typeof environmentObjects[0]) {
    if (obj.sprite >= environmentSprites.length) return;

    // environmentSprites entries: { img, baseScale }
    const spriteEntry = environmentSprites[obj.sprite];
    if (!spriteEntry || !spriteEntry.img?.complete) return;
    const sprite = spriteEntry.img;
    const baseScale = spriteEntry.baseScale ?? 1;

    const iso = worldToIso(obj.x, obj.y);
    const screenX = iso.x - cameraX + canvas.width / 2;
    const screenY = iso.y - cameraY + canvas.height / 2;

    // Final scale: per-file baseScale * per-instance random scale * tileScale
    const finalScale = baseScale * obj.scale * tileScale;
    const width = sprite.width * finalScale;
    const height = sprite.height * finalScale;

    // Skip if outside viewport
    if (screenX < -width || screenX > canvas.width + width ||
        screenY < -height || screenY > canvas.height + height) {
      return;
    }

    ctx.drawImage(
      sprite,
      screenX - width / 2,
      screenY - height,
      width,
      height
    );
  }
  
  // Main render loop
  function render() {
    if (!ctx || !texturesLoaded) return;
    
    // Clear canvas
    ctx.fillStyle = '#87CEEB'; // Sky blue background
    ctx.fillRect(0, 0, canvas.width, canvas.height);
    
    // Calculate visible tile range
  // Calculate visible tile range using scaled tile size
  const w = TILE_WIDTH();
  const h = TILE_HEIGHT();
  const tilesAcross = Math.ceil(canvas.width / w) + 4;
  const tilesDown = Math.ceil(canvas.height / h) + 4;
  const startX = Math.max(0, Math.floor(-cameraX / w) - 10);
  const startY = Math.max(0, Math.floor(-cameraY / h) - 10);
  const endX = Math.min(MAP_SIZE, startX + tilesAcross + 20);
  const endY = Math.min(MAP_SIZE, startY + tilesDown + 20);
    
    // Draw tiles
    for (let y = startY; y < endY; y++) {
      for (let x = startX; x < endX; x++) {
        drawTile(x, y);
      }
    }
    
    // Draw environment objects
    for (const obj of environmentObjects) {
      // Only draw objects in visible range
      if (obj.x >= startX - 5 && obj.x <= endX + 5 &&
          obj.y >= startY - 5 && obj.y <= endY + 5) {
        drawEnvironmentObject(obj);
      }
    }
    
    // Draw minimap
    drawMinimap();
  }
  
  // Draw a simple minimap
  function drawMinimap() {
  const minimapSize = 150;
    const minimapX = canvas.width - minimapSize - 10;
    const minimapY = 10;
    const scale = minimapSize / MAP_SIZE;
    
    // Background
    ctx.fillStyle = 'rgba(0, 0, 0, 0.5)';
    ctx.fillRect(minimapX, minimapY, minimapSize, minimapSize);
    
    // Border
    ctx.strokeStyle = 'rgba(255, 255, 255, 0.8)';
    ctx.lineWidth = 2;
    ctx.strokeRect(minimapX, minimapY, minimapSize, minimapSize);
    
    // Camera viewport indicator
  // Map camera position to tile-space then to minimap pixels
  const w2 = TILE_WIDTH();
  const h2 = TILE_HEIGHT();
  const viewX = (-cameraX / w2) * scale;
  const viewY = (-cameraY / h2) * scale;
  const viewWidth = (canvas.width / w2) * scale;
  const viewHeight = (canvas.height / h2) * scale;
    
    ctx.strokeStyle = 'rgba(255, 255, 0, 0.8)';
    ctx.lineWidth = 2;
    ctx.strokeRect(
      minimapX + viewX,
      minimapY + viewY,
      viewWidth,
      viewHeight
    );
  }
  
  // Update camera position based on keyboard input
  function updateCamera() {
    if (keys['w'] || keys['W']) cameraY += CAMERA_SPEED;
    if (keys['s'] || keys['S']) cameraY -= CAMERA_SPEED;
    if (keys['a'] || keys['A']) cameraX += CAMERA_SPEED;
    if (keys['d'] || keys['D']) cameraX -= CAMERA_SPEED;
    
    // Clamp camera to map bounds
    const maxX = (MAP_SIZE * TILE_WIDTH()) / 2;
    const maxY = (MAP_SIZE * TILE_HEIGHT()) / 2;
    cameraX = Math.max(-maxX, Math.min(maxX, cameraX));
    cameraY = Math.max(-maxY, Math.min(maxY, cameraY));
  }
  
  // Game loop
  function gameLoop() {
    updateCamera();
    render();
    requestAnimationFrame(gameLoop);
  }
  
  // Handle keyboard input
  function handleKeyDown(e: KeyboardEvent) {
    keys[e.key] = true;
  }
  
  function handleKeyUp(e: KeyboardEvent) {
    keys[e.key] = false;
  }
  
  // Resize canvas to fill window
  function resizeCanvas() {
    canvas.width = window.innerWidth;
    canvas.height = window.innerHeight;
  }
  
  onMount(() => {
    ctx = canvas.getContext('2d')!;
    
    resizeCanvas();
    window.addEventListener('resize', resizeCanvas);
    window.addEventListener('keydown', handleKeyDown);
    window.addEventListener('keyup', handleKeyUp);
    
    loadTextures().then(() => {
      gameLoop();
    });
    
    return () => {
      window.removeEventListener('resize', resizeCanvas);
      window.removeEventListener('keydown', handleKeyDown);
      window.removeEventListener('keyup', handleKeyUp);
    };
  });
</script>

<canvas bind:this={canvas}></canvas>

<div class="instructions">
  <p>Use <strong>W A S D</strong> to pan the camera</p>
  {#if !texturesLoaded}
    <p>Loading textures...</p>
  {/if}
</div>

<style>
  canvas {
    display: block;
    width: 100%;
    height: 100vh;
    background: #87CEEB;
  }
  
  .instructions {
    position: fixed;
    top: 10px;
    left: 10px;
    background: rgba(0, 0, 0, 0.7);
    color: white;
    padding: 15px;
    border-radius: 5px;
    font-family: Arial, sans-serif;
    font-size: 14px;
  }
  
  .instructions p {
    margin: 5px 0;
  }
  
  .instructions strong {
    color: #ffff00;
  }
</style>
