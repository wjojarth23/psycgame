# Water Texture

Place your water tile texture here as `water.png`.

**Requirements:**
- 512x512 pixels
- Outer 150px should be grass/ground
- Inner 212x212 pixels should be pure water
- The texture should seamlessly blend grass edges with water center

The game will automatically clip different regions of this texture to create shorelines:
- Plain water: uses center water area
- Shore edges: includes appropriate grass edges based on neighboring tiles