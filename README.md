# Autonomous Maze-Solving Agent
A lightweight maze-solving simulation where an autonomous agent explores an unknown grid, remembers and prunes dead ends, and uses pheromone reinforcement to converge on the shortest path—without prior map knowledge or global pathfinding algorithms (like A* or Dijkstra).
## How It Works
 * Dead-End Pruning: Any non-start/non-goal cell reduced to \le 1 open neighbor is marked as a dead end, collapsing entire dead-end branches backward across episodes.
 * Loop Erasure: Cyclic wandering is stripped from completed trajectories before scoring so redundant loops are never rewarded.
 * Pheromone Reinforcement: Reaching the goal deposits a reward inversely proportional to path length (R \propto 1/L), biasing epsilon-greedy decisions toward shorter routes over time.
## Project Files
 * maze_agent.html — Interactive HTML5 Canvas simulation with real-time visualization, pheromone heatmaps, speed controls, and live telemetry.
 * maze_learner.py — Zero-dependency Python implementation (random, collections) with ASCII grid rendering and episode logging.
## Quick Start
### Web Simulation
Open maze_agent.html directly in any modern web browser.
### Python Version
Requires Python 3.7+ (no external packages needed):
python maze_learner.py

## Legend (Python Output)
| Symbol | Meaning |
|---|---|
| S / E | Start / Exit (Goal) |
| # | Wall |
| x | Remembered dead end |
| * | Shortest discovered path |
