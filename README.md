# sudoku-solver-Prodigy-SD-02
# Sudoku Solver using Python

A simple Sudoku Solver built in Python using the **Backtracking Algorithm** and **Recursion**. The program takes an incomplete Sudoku puzzle, fills in the missing values while following Sudoku rules, and prints the solved board.

---

## Features

* Solves any valid 9×9 Sudoku puzzle
* Uses recursion and backtracking to find the solution
* Validates every move before placing a number
* Prints both the original puzzle and the solved puzzle
* Lightweight implementation using only Python's standard library

---

## How It Works

The solver follows the **Backtracking** approach:

1. Find the next empty cell in the Sudoku board.
2. Try placing numbers **1 through 9**.
3. Check whether the number is valid by verifying:

   * The current row
   * The current column
   * The corresponding 3×3 subgrid
4. If the placement is valid, recursively attempt to solve the remaining board.
5. If a dead end is reached, remove the number (backtrack) and try the next possibility.
6. Continue until the puzzle is completely solved.

---

## Project Structure

```text
.
├── sudoku_solver.py
└── README.md
```

---

## Functions

### `solve(board)`

Recursively solves the Sudoku puzzle using backtracking.

### `valid(board, num, pos)`

Checks whether placing a given number at a specific position follows Sudoku rules.

### `find_empty(board)`

Searches for the next empty cell (represented by `0`).

### `print_board(board)`

Prints the Sudoku board in a readable 9×9 format.

---

## Input Format

Empty cells should be represented using `0`.

Example:

```python
board = [
    [7,8,0,4,0,0,1,2,0],
    [6,0,0,0,7,5,0,0,9],
    [0,0,0,6,0,1,0,7,8],
    [0,0,7,0,4,0,2,6,0],
    [0,0,1,0,5,0,9,3,0],
    [9,0,4,0,6,0,0,0,5],
    [0,7,0,3,0,0,0,1,2],
    [1,2,0,0,0,7,4,0,0],
    [0,4,9,2,0,6,0,0,7]
]
```

---

## Sample Output

```text
Original Sudoku

7 8 0 | 4 0 0 | 1 2 0
6 0 0 | 0 7 5 | 0 0 9
0 0 0 | 6 0 1 | 0 7 8
- - - - - - - - - - - - -
...

Solved Sudoku

7 8 5 | 4 3 9 | 1 2 6
6 1 2 | 8 7 5 | 3 4 9
4 9 3 | 6 2 1 | 5 7 8
- - - - - - - - - - - - -
...
```

---

## Time Complexity

Since Sudoku solving is a constraint satisfaction problem, the worst-case time complexity is approximately:

```
O(9^(n²))
```

where **n²** represents the number of empty cells. Although the theoretical complexity is high, backtracking significantly reduces unnecessary computations by pruning invalid possibilities early.

---

## Requirements

* Python 3.x

No external libraries are required.

---

## Concepts Used

* Python
* Recursion
* Backtracking
* Constraint Satisfaction
* Matrix Traversal
* Algorithm Design

---

## Future Improvements

* Accept Sudoku input from the user.
* Read puzzles from a file.
* Detect invalid or unsolvable Sudoku boards.
* Generate random Sudoku puzzles.
* Build a graphical user interface (GUI) using Tkinter or PyQt.

---

## Author

Developed as a practice project to strengthen understanding of recursion, backtracking, and algorithmic problem-solving using Python.



