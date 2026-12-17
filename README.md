# drone_challenge

A 3D drone delivery game in **C++ and OpenGL**: fly a drone over a procedurally generated terrain,
avoid trees and houses, pick up packages and drop them in their delivery zones.

> It is built on a provided OpenGL framework (`gfx-framework-master`); my code is in
> [`src/lab_m1/drone_challenge`](gfx-framework-master/src/lab_m1/drone_challenge).

![Gameplay](docs/gameplay.gif)

## Features

- **Third-person camera** that follows the drone, plus a **minimap** rendered from a top-down
  orthographic camera.
- **Terrain** shaped on the GPU: the vertex shader raises each vertex by a noise function, and the
  fragment shader blends earth and grass by the same noise value.
- **Random world:** trees and houses are placed at random positions on every restart.
- **Collisions** of the drone with the terrain and with every obstacle shape: tree trunks
  (cylinders), tree crowns (cones), house walls (cubes) and roofs (prisms).
- **Deliveries:** fly into a package and press `Space` to attach it, carry it to its zone and
  press `Space` again to drop it; an **arrow** points to the next target.
- The game restarts after all packages are delivered.

## Controls

| Action | Key |
|---|---|
| Climb | `W` |
| Fly forward / back / left / right | `W` + `↑` / `↓` / `←` / `→` |
| Descend | `S` |
| Turn left / right | `A` / `D` |
| Tilt the drone | arrow keys |
| Pick up / drop a package | `Space` |
| Rotate the camera | right mouse button + drag |
| Restart | `R` |

## Code structure

| File | What it does |
|---|---|
| `drone_challenge.cpp` | game loop, cameras, input and delivery logic |
| `lib/objects3D.cpp` | meshes: drone, trees, houses, package, delivery zone, arrow |
| `lib/obstacles.cpp` | random placement of obstacles, packages and zones |
| `headers/camera.h` | third-person and minimap cameras |
| `shaders/` | terrain shaders: noise-based height and color |

## Build and run

```bash
cd gfx-framework-master
mkdir build && cd build
cmake ..
cmake --build .
```

Then run the generated executable from the `build` folder; the framework's
[README](gfx-framework-master/README.md) has the details for each operating system.
