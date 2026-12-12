# Task 2: around obstacles, with two cameras

[← Overview](../README.md)

![Task 2](../media/task2_obstacles.gif)

*4x speed. [Video at normal speed](../videos/task2_obstacles.mp4). The pink frames are the obstacles that the camera has found.*

A wall, two pillars and a block stand between the cubes and the bin. Nobody tells the arm where they are.

1. **Overhead camera:** YOLOv8 finds the cubes. The obstacles come from the depth image: whatever stands on the table and is not a cube, the bin or the arm is one. This needs no training, so an obstacle can have any shape and colour.
2. If an obstacle hides the wanted cube, the **wrist camera** searches behind the obstacles.
3. The arm plans its paths over or around the obstacles. If it cannot reach the cube from straight above, the gripper leans to the side.
4. At the end the overhead camera checks that the cube is in the bin and that no obstacle has moved.

## Results

| Test | Result |
|---|---|
| Cubes and obstacles in random places | 12 of 12 in the bin |
| Fixed obstacles, cubes in random places | 7 of 8 in the bin |
| Cube completely hidden behind a pillar (one run) | found with the wrist camera, picked |

All four obstacles were found in every run and none was touched. A run takes 36 to 54 s. In the one that failed, the cube slipped out of the leaning gripper, and the overhead camera noticed it.

## Limits

- A cube right behind a tall pillar, seen from the robot, is out of reach, because the forearm would touch the pillar. The arm then stops with an error. In an earlier set of 20 runs this happened three times.
- The obstacles are looked at once, at the start of a run.
