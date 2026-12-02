# AlgoViz

**Learn algorithms by watching them run.** Sorting and pathfinding algorithms, animated step by step.

**Live:** [algorithm-visualizer-theta-opal.vercel.app](https://algorithm-visualizer-theta-opal.vercel.app/)

![A* searching a grid in AlgoViz](docs/pathfinder.jpg)

My first React project. Algorithms clicked for me once I could see them move, so I built the tool I wanted when I was learning.

## What's inside

**Sorting:** Bubble, Selection and Insertion sort. Bars light up as they're compared and swap places as they move, with adjustable speed and array size. Each algorithm comes with its pseudocode and code.

**Pathfinding:** A\*, Dijkstra, breadth-first search and depth-first search on a grid you can edit.

- Drag to draw walls, and add weighted cells that cost more to cross
- Move the start and finish points
- Watch the visited cells spread out, then see the final path

Each algorithm comes with a short explanation of how it works and when to use it.

## How it works

Each algorithm runs to completion first and records every step it takes (each comparison, swap or visited cell). The UI then replays that list with timeouts. This keeps the algorithms as plain, testable functions, separate from the animation code.

```
src/
  sort/
    algorithms/     # bubble, selection, insertion: build a list of steps, then play it
    components/     # bars, controls, speed and size sliders
  path/
    algorithms/     # A*, Dijkstra, BFS, DFS: return visited cells and the path
    PathfindingVisualizer/  Node/  Guide/  Info/
```

## Stack

React 18 · React Router · Material UI · react-syntax-highlighter · Create React App · Vercel

## Run it locally

```bash
npm install
npm start      # http://localhost:3000
```

## What I'd do next

- Pause, step and scrub through the animation, not just play it
- Merge sort, quick sort and heap sort
- Run two algorithms side by side on the same grid
- Rebuild on Vite with TypeScript, and add keyboard controls for the grid

---

Built by [Joel Cyril Odoom](https://portfolio-o-eight.vercel.app) in 2024.
