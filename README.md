# Voxel Engine

An open-world voxel game engine written from scratch in C++ and OpenGL. The goal was to recreate the core of Minecraft while teaching myself modern graphics programming, multithreading, and engine architecture along the way.

The world is infinite in X/Z, generated procedurally with Perlin noise, streamed in and out around the player, and saved to disk as compressed chunk files.

## Features

**World generation and streaming**
- Procedural terrain from 2D Perlin noise (`glm::perlin`), layered into grass, dirt, and stone
- Chunks are 16 x 256 x 16 blocks, stored in flat `uint8_t` arrays
- Circular chunk streaming around the player: 8 chunk render radius, 10 chunk unload radius
- Chunk loading, generation, and meshing run on a thread pool, with GPU uploads handed back to the main thread through a completed-chunk queue

**Rendering**
- Per-chunk meshes with hidden face culling (only faces next to air or transparent blocks are emitted)
- Texture atlas (`resources/terrain.png`) with per-face UV lookup through a block manager
- Per-vertex ambient occlusion, with quad diagonal flipping to avoid the anisotropy artifact
- Sunlight propagation stored in a per-chunk light map
- Distance and view-direction chunk culling, with the render list sorted front-to-back

**Physics and interaction**
- AABB collision against the surrounding blocks, resolved with minimum-translation vectors
- DDA voxel raycasting (Amanatides and Woo style) from the camera, returning distance to the nearest solid block
- First-person camera with mouse look and scroll-wheel zoom

**Persistence**
- Chunks are written to `saves/chunks/chunk_<x>_<z>.bin` when unloaded and reloaded from disk when they come back into range
- Custom bit-packed run-length encoding for block data

## Tech stack

| Area | Tools |
| --- | --- |
| Languages | C++17, C, GLSL |
| Graphics | OpenGL, glad |
| Windowing and input | GLFW |
| Math | GLM |
| Image loading | stb_image |
| Build | Makefile (primary), CMake |

## Controls

| Input | Action |
| --- | --- |
| `W` `A` `S` `D` | Move |
| Mouse | Look around |
| Scroll wheel | Zoom (field of view) |
| `Esc` | Quit |

## Building and running

The included `makefile` is set up for macOS on Apple Silicon and links GLFW from `./lib` along with the Cocoa, OpenGL, IOKit, and CoreFoundation frameworks.

```bash
git clone https://github.com/conradmutai/Voxel-Engine.git
cd Voxel-Engine
make
./voxel_game
```

To rebuild from scratch:

```bash
make clean && make
```

The executable looks for `shader.vs`, `shader.fs`, and `resources/terrain.png` next to itself, so run it from the project root (or keep those files beside the binary).

Building on Linux or Windows would mean swapping the linker flags in the `makefile` for your platform's GLFW and OpenGL libraries.

## Project structure

```
.
├── src/         # C++ and C sources (chunk, chunkmanager, raycaster, chunkserializer, ...)
├── include/     # Headers and third-party includes (glad, GLM, stb_image, KHR)
├── lib/         # Prebuilt GLFW library
├── resources/   # Texture atlas
├── shader.vs    # Vertex shader
├── shader.fs    # Fragment shader
└── makefile
```

### How the pieces fit together

- **`ChunkManager`** owns every active chunk. Each frame it streams chunks in and out around the player, queues load and rebuild jobs onto the thread pool, runs visibility culling, and builds the sorted render list.
- **`Chunk`** holds block and light data, generates terrain, builds its mesh on a worker thread, and uploads it to the GPU on the main thread.
- **`BlockManager`** maps block IDs to atlas UVs per face and tracks which blocks are transparent.
- **`RayCaster`** walks the voxel grid with a DDA traversal to find the first solid block along a ray.
- **`ChunkSerializer`** handles saving and loading chunk files with the custom RLE compression.

## Roadmap

- [ ] Block breaking and placing using the existing raycaster
- [ ] Gravity, jumping, and a proper player controller
- [ ] More block types and biomes
- [ ] Greedy meshing
- [ ] Frustum culling in place of the current angle-based check

## Why I built this

I wanted to learn OpenGL and push my C++ further, and a voxel engine touches nearly everything: rendering, memory layout, concurrency, collision, and file I/O. Most of the interesting bugs came from chunk boundaries, such as meshing against neighbors that haven't loaded yet and getting the thread pool and GPU upload handoff right.
