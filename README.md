# MiniMicroMouse

Maze-solving software for a micromouse robot, built as a team project in the TUM Advisor Tutorium (2023–2024). The team was split into a software group, which I led, and a hardware group of electrical engineering students who built the robot.

This repository is a fork of the team's shared setup. My contribution is the maze-solving code in `floodfill_sketch.cpp` and `alg.cpp`.

## What's here

| File | Description |
|---|---|
| `floodfill_sketch.cpp` | Breadth-first flood fill on a 16×16 maze, with shortest-path reconstruction by backtracking from the goal to the start. Runs standalone on a hard-coded test maze. |
| `alg.cpp` | The same flood-fill idea written against the [micromouse simulator (mms)](https://github.com/mackorone/mms) API, which marks reachable cells by colouring them. |
| `API.h`, `API.cpp` | Interface to the mms simulator, which communicates over stdin/stdout. |
| `init.ino` | Empty Arduino sketch for the robot. |

## How it works

The maze is a grid of cells, where `1` is a wall and `0` is open. Starting from the entrance, the algorithm visits cells in breadth-first order and records, for every cell it reaches, the cell it came from. When it reaches the goal, it follows those records back to the start. Because BFS explores cells in order of distance, the path it returns is a shortest one.

## Run it

```bash
g++ -std=c++17 floodfill_sketch.cpp -o floodfill
./floodfill
```

This prints the path as a list of `(row, column)` cells, then the maze with visited cells marked as `2`.

## Status

The standalone flood fill works on the test maze. Connecting `alg.cpp` to the simulator, and from there to the robot, was not finished during the project, so the robot never ran this code end to end.
