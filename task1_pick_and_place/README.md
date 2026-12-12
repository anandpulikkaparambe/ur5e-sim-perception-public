# Task 1: pick and place with two cameras

[← Overview](../README.md)

![Task 1](../media/task1_pick_and_place.gif)

*2x speed. [Video at normal speed](../videos/task1_pick_and_place.mp4)*

Four cubes lie on a table. The arm finds the one with the wanted colour and drops it into the bin.

1. **Overhead camera:** where are the cubes? If the arm hides the wanted one, it moves aside and the camera looks again.
2. The arm moves above the cube on a short path.
3. **Wrist camera:** exact position and rotation from close by. If the cube has moved a little, the arm lines up with it again.
4. It grasps and lifts. The wrist camera must not see the cube on the table any more.
5. It drops the cube into the bin, moves aside, and the **overhead camera** checks that it is inside.

## Results

| Test | Result |
|---|---|
| Random positions and rotations, colours in turn | 36 of 36 in the bin, no other cube moved, 23 to 29 s each |
| Arm hides the cube at the start | moves aside, finds it, picks it |
| Cube moved 25 mm after the overhead look | corrected with the wrist camera, picked |
| Cube taken away after the overhead look | stops with an error |
| Wanted cube is not there | stops with an error |

The last four were run once each. In the random tests the cubes were at least 15 cm apart. One cube is picked per run.
