# OctoNav — Spatial Data Pipeline

> Turning raw LiDAR scans of a campus building into the walkable graph an indoor navigation app routes on.

OctoNav is an indoor navigation app for SIT's campus, built by an 8-person team. **I own the spatial data pipeline and the internal level editor** — everything between "a LiDAR scan exists" and "the app has a graph to run pathfinding on."

> **Note:** this is a showcase repo. The source lives in a private team repository under DigiPen's copyright, so this page documents the design and results instead of the code.

## Results

Measured on a real 1.1M-point floor scan (Release build, validated against brute force):

| Operation | Time |
|---|---|
| Nearest-point query (octree) | **2.4 µs** |
| Nearest-point query (brute force) | 1,166 µs |
| k-nearest-neighbour query (k = 16) | 4.6 µs |
| Octree build | 80 ms |
| Full scan clean (levelling, noise, ceiling) | < 0.6 s |
| Occupancy grid build | 6.9 ms |
| Walk graph build | 5.8 ms |

**~490× faster** nearest-point lookups than brute force.

## Pipeline

```mermaid
flowchart LR
    A[PLY scan<br/>binary / ASCII] --> B[PLY loader]
    B --> C[FloorOctree]
    C --> D[ScanCleaner<br/>level · noise · ceiling]
    D --> E[Occupancy grid]
    E --> F[Walk graph]
    F --> G[App pathfinding]
    C -. queries .-> H[Level editor<br/>view · pick · edit]
    H --> I[PLY / JSON export]
```

## What I built

- **PLY loader** — binary (little/big-endian) and ASCII point-cloud formats.
- **FloorOctree** — AABB, radius, k-nearest-neighbour, frustum and raycast queries, each tested against a brute-force reference.
- **ScanCleaner** — a C++ port of a teammate's Python cleaning tool: robust floor-plane fitting and levelling, then noise and ceiling labelling using the octree's k-NN queries. Output matches the Python version exactly on the reference scan.
- **Level editor** — point-cloud viewer with orbit camera and frustum culling, click-to-pick, box-select delete with undo/redo, walkable-area painting, PLY and JSON export.

## Design decisions

- **Port the cleaner to C++ instead of calling the Python tool.** One toolchain, one build, and the cleaner can reuse the octree instead of rebuilding its own index.
- **JSON for authored data, not binary.** Navigation data changes by hand; JSON diffs cleanly in Git and is easy to review.
- **Octree over a uniform grid.** Indoor scans are dense along walls and floors and empty elsewhere; an octree adapts to that, a grid wastes memory on empty cells.

## What I'd do next

- Parallelise the cleaning passes — noise labelling is the slowest stage.
- Benchmark against a k-d tree for the k-NN-heavy cleaning step.

## Stack

C++17 · OpenGL · ImGui · doctest · Git · Jira
