# Maze Solver using A* Search

## About the Project
This project solves a maze using the A* Search algorithm. It finds the shortest path between a starting point and a goal while avoiding blocked cells.

## Features
- Represents the maze using a 2D grid.
- Uses the A* Search algorithm.
- Uses Manhattan distance as the heuristic.
- Finds the shortest available path.
- Displays the maze and the path using Matplotlib.
- Handles cases where no path is available.

## Technologies Used
- Python
- Google Colab
- Matplotlib
- NumPy
- Heapq

## How It Works
The maze contains open cells and blocked cells. The algorithm explores possible paths and calculates the cost of reaching each cell.

It uses:
- **G-score:** Cost from the starting point.
- **H-score:** Estimated distance to the goal.
- **F-score:** Total estimated cost (G-score + H-score).

The algorithm selects the cell with the lowest estimated cost until it reaches the goal or determines that no path exists.

## Visualization
The maze is displayed using different colors:

- White – Open cells
- Black – Walls
- Light blue – Explored cells
- Green – Shortest path
- Blue square – Starting point
- Red star – Goal

## How to Run
1. Download the notebook.
2. Open [Google Colab](https://colab.research.google.com/).
3. Upload `Maze_Solver_A_Star.ipynb`.
4. Run the code cells.

## Conclusion
Through this project, I learned how the A* Search algorithm works and how heuristic functions help find an optimal path. I also learned how to represent and visualize a maze using Python.
