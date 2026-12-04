# Tower of Hanoi Move Planner

**Course:** UCEST105 Algorithmic Thinking with Python
**College:** MEA Engineering College | **Department:** CSE
**Project:** Microproject 14 , Team Project



All members reviewed the full code and can explain the complete solution individually.

## Problem Statement
A student club demonstrates a puzzle with three pegs and a stack of different-sized disks. Only one disk may move at a time, and a larger disk must never be placed on a smaller one. The goal is to move the whole stack from the first peg (A) to the third peg (C) in the fewest possible moves.

## Selected Strategy and Justification
**Strategy: recursion (divide and conquer).**
To move `n` disks from A to C:
1. Move the top `n-1` disks from A to B (using C as spare).
2. Move the largest disk from A to C.
3. Move the `n-1` disks from B to C (using A as spare).

Recursion fits because the problem repeats on a smaller stack. It gives the minimum of `2^n - 1` moves and keeps the code short and readable.

## Features
- Validates input (only positive whole numbers)
- Prints every move step by step
- Checks that no larger disk is placed on a smaller one
- Shows total moves next to the theoretical minimum (`2^n - 1`)
- Prints the final state of all pegs

## Tools Used
- Python 3.x (standard library only)
- Visual Studio Code
- Git and GitHub (shared repository, one collaborator account per member)
- RAPTOR (flowchart)

No external packages are needed, so `requirements.txt` has no dependencies.

## Execution Steps
```bash
git clone https://github.com/<username>/TowerOfHanoi_<RollNo>.git
cd TowerOfHanoi_<RollNo>
python -m venv venv
source venv/bin/activate      # Windows: venv\Scripts\activate
python hanoi.py
```

## Sample Input / Output
**Input**
```
Enter number of disks: 3
```
**Output**
```
Step 1 : Move disk 1 from A to C
Step 2 : Move disk 2 from A to B
Step 3 : Move disk 1 from C to B
Step 4 : Move disk 3 from A to C
Step 5 : Move disk 1 from B to A
Step 6 : Move disk 2 from B to C
Step 7 : Move disk 1 from A to C
Total moves: 7
Minimum (2^n - 1): 7
Final pegs: {'A': [], 'B': [], 'C': [3, 2, 1]}
```

## Test Cases
| Input | Expected Output |
|---|---|
| 1 | 1 move |
| 2 | 3 moves |
| 3 | 7 moves |
| 4 | 15 moves |
| 0 | Invalid input |
| -2 | Invalid input |
| abc | Invalid input |

## Team Workflow
- One shared repository, with every member added as a collaborator
- Each member committed their own part under their own account
- Members ran `git pull` before every `git push` to avoid conflicts
- Code was peer-reviewed before the final commit

## Commit History Plan
| # | Commit Message | Author |
|---|---|---|
| 1 | Initial commit: README draft | Member 3 |
| 2 | Add recursive hanoi() function | Member 1 |
| 3 | Add peg setup using dictionary of lists | Member 1 |
| 4 | Add illegal-move check | Member 1 |
| 5 | Add input validation | Member 2 |
| 6 | Add move counter and 2^n - 1 comparison | Member 2 |
| 7 | Add test cases and results | Member 2 |
| 8 | Add pseudocode and flowchart files | Member 2 |
| 9 | Update README with screenshots | Member 3 |
| 10 | Final cleanup and report/PPT links | Member 3 |


## Conclusion
Working as a team, we solved the Tower of Hanoi puzzle using recursion. The program follows every puzzle rule and always uses the minimum `2^n - 1` moves. Future work could include a visual display of the pegs and an iterative version.
