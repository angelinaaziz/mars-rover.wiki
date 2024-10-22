Welcome to the mars-rover wiki!
# Mars Rover Take-Home Challenge

## Overview
This project simulates the control of one or more Mars Rovers moving across the surface of Mars. Each rover is instructed to move on a grid with commands to turn left, right, or move forward. If a rover moves off the grid, it will be marked as 'LOST', and its last valid grid position is recorded.

## Problem Statement
Write a program that:
- Models the world as a grid of size m x n.
- Reads input to update the position and orientation of multiple rovers.
- Outputs the final state of each rover, including its last valid position and orientation if it gets lost.

### Input Format
The input will be in the following format:

Where:
- `m n` are the grid dimensions.
- `(x, y, direction)` is the initial position and orientation of a rover. Direction can be N (North), E (East), S (South), W (West).
- `movement_commands` is a sequence of commands where:
  - `L`: Rotate left.
  - `R`: Rotate right.
  - `F`: Move forward.

#### Example Input:
4 8 
(2, 3, E) 
LFRFF 

(0, 2, N) 
FFLFRFF


### Output Format
For each rover, output its final position and orientation. If the rover is lost, append `LOST`.

#### Example Output:

(4, 4, E) (0, 4, W) LOST
