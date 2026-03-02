# ART (25%)

# 1. Mood Analysis

The artistic direction of the game follows a humoristic and light-adventure style inspired by classic retro platformers such as Alex Kidd in Miracle World. The overall mood is playful, colorful, and energetic, avoiding dark or realistic aesthetics.

The objective of the art direction is to create a nostalgic but visually polished retro world. The style focuses on clarity, exaggeration, and readability to ensure that gameplay elements are immediately recognizable.

The visual identity is based on:

- Simplified shapes  
- Bold silhouettes  
- Strong color contrast  
- Expressive character animations  

Enemies are designed to look funny rather than threatening, reinforcing the light tone of the game.

## Concept Art Direction

### Main Character

The main character design emphasizes:

- Large ears  
- Spiky hair  
- High-contrast outfit  
- Exaggerated facial expressions  

Movement uses squash and stretch principles to enhance personality while maintaining pixel-art consistency.

### Environment

The environment art includes stylized elements such as rounded trees, geometric rocks, and vibrant skies. Castle interiors use bold brick patterns and simple shading to preserve the retro aesthetic.

The emotional goal is to create a friendly and dynamic atmosphere that feels cohesive and visually clean.

# 2. Sprites

All sprite sheets follow strict technical requirements:

- PNG format only  
- Transparent background  
- Power-of-two resolutions only  
- Grid-aligned frames  
- Ordered animations left to right, top to bottom  

Allowed resolutions:

- 64x64  
- 128x128  
- 256x256  
- 512x512  

Non power-of-two sizes are not permitted.

## Main Character Sprite Sheet

File: alex_character_spritesheet.png  
Resolution: 512x512  

Each frame maintains consistent dimensions (64x64 pixels) and shares the same baseline alignment.

Included animations:

- Idle  
- Walk cycle  
- Run cycle  
- Jump  
- Attack  
- Hit reaction  
- Victory animation  

All frames are sequentially organized for direct engine implementation.

## Enemy Sprite Sheet

File: enemy_spritesheet.png  
Resolution: 256x256  

Each enemy contains a complete animation loop (walk, hover, or attack). Scale and pixel density remain consistent across all enemies.

## Effects and Items

Effects Sprite Sheet:

- Explosion animation  
- Dust impact  
- Hit spark  
- Collectible sparkle  
- Resolution: 256x256  

Items Sprite Sheet:

- Coins  
- Power-ups  
- Extra life  
- Keys  
- Collectibles  
- Resolution: 256x256  

All assets are centered within their grid cells and follow consistent lighting direction.

# 3. Level Art

## Tileset Specifications

File: level_tileset.png  
Resolution: 512x512  
Tile size: 32x32  
Grid layout: 16x16  

The tileset is ready for implementation in a tile-based level editor.

Included tile categories:

Terrain:

- Grass top  
- Dirt layers  
- Slopes  
- Platform variations  

Environment Props:

- Trees  
- Rocks  
- Decorative elements  

Hazards:

- Spikes  
- Lava  
- Water  
- Breakable blocks  

All tiles are seamless and properly aligned. Solid terrain and hazards are clearly distinguishable to ensure gameplay readability.

# 4. Technical Compliance

All art assets strictly comply with:

- PNG format  
- Transparent backgrounds where required  
- Power-of-two resolutions  
- Grid-aligned sprite frames  
- Consistent pixel density  
- No anti-aliasing or blurred scaling  

This guarantees pixel-perfect rendering and compatibility with retro-style pipelines.