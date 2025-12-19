# 8-Puzzle Search Algorithms Project

## Overview
This project implements three uninformed search algorithms—BFS, UCS, and IDS—to solve the classic 8-Puzzle problem.  
The 8-Puzzle consists of a 3×3 grid with tiles numbered 1–8 and one empty space (0). The goal is to arrange tiles sequentially.

**Initial State:**
1 2 3
4 0 5
6 7 8

markdown
Copy code
**Goal State:**
1 2 3
4 5 6
7 8 0

markdown
Copy code

## Algorithms Implemented
- BFS: Finds shortest path but memory-heavy.
- UCS: Explores nodes efficiently, optimal path.
- IDS: Memory-efficient, may explore more nodes.

## Metrics Tracked
- Nodes explored
- Execution time
- Maximum memory used
- Solution path cost

## Example Results
| Algorithm | Nodes Explored | Execution Time (s) | Max Memory | Path Cost |
|-----------|----------------|------------------|------------|-----------|
| BFS       | 6027           | 0.8254           | 3076       | 14        |
| UCS       | 4391           | 0.3211           | 2496       | 14        |
| IDS       | 17635          | 0.5414           | 3108       | 16        |

## Visualization
- Bar charts comparing nodes explored, execution time, memory usage, and solution path cost.
- Solution steps printed on 3×3 grid.

## Conclusion
- UCS provides best combination of speed and memory for small 8-Puzzle.
- IDS useful when memory is limited.
- BFS guarantees shortest solution but memory-intensive.
- For larger problems, informed search (A* with heuristics) is recommended.

## References
1. Russell, S., & Norvig, P. (2020). Artificial Intelligence: A Modern Approach (4th Edition).
2. Python 3 official documentation: https://www.python.org/doc/
3. Course project reference examples.