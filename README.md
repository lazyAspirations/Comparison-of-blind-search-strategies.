# Maze Solver: BFS vs. DFS Comparison

This project implements and compares two fundamental Artificial Intelligence search strategies—**Breadth-First Search (BFS)** and **Depth-First Search (DFS)**—to solve a grid-based maze. [cite_start]The goal is to demonstrate how the choice of data structure in the search frontier influences the path and efficiency of an autonomous agent[cite: 21, 22].

---

## 🚀 Features

* [cite_start]**Breadth-First Search (BFS):** Explores the maze layer by layer, guaranteed to find the shortest path in an unweighted grid[cite: 47].
* [cite_start]**Depth-First Search (DFS):** Explores as far as possible along each branch before backtracking[cite: 46].
* [cite_start]**Visual Output:** Renders the solution directly in the terminal, marking the path with dots (`.`)[cite: 37].
* [cite_start]**Custom Maps:** Easily load different maze configurations using `.txt` files[cite: 28, 29].

---

## 🛠️ Installation & Setup

[cite_start]To run this project, you need **Python** and a code editor like **Visual Studio Code**[cite: 3, 5].

1.  **Install Python:** Download from [python.org](https://python.org). [cite_start]During installation, ensure you check the box **"Add Python to PATH"**[cite: 5, 6].
2.  **Setup VS Code:**
    * [cite_start]Install the **Python extension** (published by Microsoft) from the Extensions menu (`Ctrl + Shift + X`)[cite: 7, 11, 16].
    * [cite_start]This will also install **Pylance** for better code completion[cite: 20].
3.  **Prepare Files:** Ensure both `maze.py` and `map.txt` are in the same directory.

---

## 📖 How It Works

The system is built using three core components:

### 1. The Node Class
Represents a single state (cell) in the search tree. [cite_start]It stores the coordinates, the parent node (to reconstruct the path), and the action taken to get there[cite: 23, 24, 25].

### 2. The Frontier Class
[cite_start]This is the "strategy engine"[cite: 38]. It manages the queue of cells to be explored:
* [cite_start]**BFS Mode:** Uses a **FIFO** (First-In, First-Out) approach by removing the first element added (`pop(0)`)[cite: 47].
* [cite_start]**DFS Mode:** Uses a **LIFO** (Last-In, First-Out) approach by removing the last element added (`pop()`)[cite: 46].

### 3. The Maze Class
Handles the environment logic:
* [cite_start]**Parsing:** Reads the `.txt` file and converts it into a boolean matrix of walls[cite: 29, 31].
* [cite_start]**Neighbor Detection:** Checks adjacent cells (Up, Down, Left, Right) to ensure they are within bounds and not walls[cite: 35, 36].
* [cite_start]**Solver:** Executes the loop that adds neighbors to the frontier and tracks "explored" states to avoid infinite loops[cite: 32, 33].

---

## 🗺️ Map Format

The maze is defined in a simple text file (`map.txt`). 
* `#` represents a wall.
* `A` represents the starting point.
* `B` represents the goal.

**Example Map:**
```text
#####
#A  #
# # #
#  B#
#####
```

---

## 💻 Usage

Run the script using Python:

```bash
python maze.py
```

[cite_start]The script will output the resolution for both strategies sequentially, showing the path taken by the agent[cite: 48, 50].
