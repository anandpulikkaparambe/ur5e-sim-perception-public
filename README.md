# UR5e pick and place with YOLOv8

A UR5e with a Robotiq 2F-140 gripper looks for coloured cubes with RGB-D cameras, picks the wanted one and drops it into a bin. It runs in Gazebo with ROS 2 and MoveIt 2. YOLOv8 finds the cubes, and the depth image gives their exact position.

| Task 1 | Task 2 | Task 3 |
|---|---|---|
| ![Task 1](media/task1_pick_and_place.gif) | ![Task 2](media/task2_obstacles.gif) | ![Task 3](media/task3_shelf_three_cameras.gif) |

*Left in each animation: the simulation. Right: what YOLOv8 sees in the overhead camera (top) and the wrist camera (bottom); in task 3 in the front, wrist and overhead cameras (top to bottom). 2x speed (task 2: 4x). Videos at normal speed: [Task 1](videos/task1_pick_and_place.mp4) · [Task 2](videos/task2_obstacles.mp4) · [Task 3](videos/task3_shelf.mp4)*

This is the follow-up of [UR5e pick and place in simulation](https://github.com/anandpulikkaparambe/ur5e-sim-pick-and-place-public), where the cube positions came from the simulator. Its four tasks get cameras one by one:

| # | Task | Result |
|---|---|---|
| 1 | [Pick and place with two cameras](task1_pick_and_place/README.md) | 36 of 36 runs with random cube positions, all four colours |
| 2 | [Around obstacles](task2_obstacles/README.md) | 19 of 20 runs, no obstacle touched |
| 3 | [From a shelf](task3_shelf/README.md) | 15 of 16 runs with all four cubes in the bin, 63 of 64 cubes |
| 4 | Two arms and doors | planned |

## How accurate are the cameras?

Compared with the true positions in Gazebo, over random cube layouts with changing light and arm poses (red, blue, green and yellow cubes):

| | Overhead camera | Wrist camera |
|---|---|---|
| Visible cubes found | 186 of 191 | 107 of 108 |
| Wrong detections | 0 | 0 |
| Position error, median | 0.8 mm | 0.6 mm |
| Position error, 95 % are below | 2.0 mm | 0.7 mm |
| Position error, worst | 25.8 mm | 8.2 mm |

The worst values are cubes that are partly hidden. The arm hides cubes from the overhead camera more often, so the grasp uses the wrist camera. These are numbers from a simulation: its cameras have no noise and no calibration error, a real setup will be less accurate.

## How it works

1. **Two cameras.** One hangs from a tripod above the table and sees everything. One sits on the gripper and looks at the cube from close by, also where the arm blocks the view from above. For the shelf, a third one looks at the racks from the front.
2. **YOLOv8 with rotated boxes** marks the top face of each cube (in the shelf its front) and gives its colour. It runs on the CPU.
3. **The depth image** gives the height, position and rotation of that face. Boxes that do not have the size of a cube are dropped.
4. **Obstacles** are not learned. Everything else that stands on the table in the depth image is one.
5. **Short arm paths.** MoveIt 2 plans a direct move if it is free, and a way around if not. The table, the bin, the other cubes and the tripod are obstacles.
6. **Did it work?** The cameras check that the cube was lifted and that it is in the bin. In the tests, Gazebo's positions confirmed it.

The training images come from the simulation and label themselves: 3556 for training and 338 for validation. The model knows ten cube colours (mAP50 0.96 over all, 0.99 for the four used here; white is the weakest with 0.77).

## What I learned

- One camera above the table is not enough: the arm hides the cube just when it matters. A second camera on the wrist sees it from there.
- YOLO is good at saying what and roughly where, the depth image at saying exactly where. Measuring the face in the depth image removed a rotation error of 3°.
- A cube that is half hidden looks like a smaller cube somewhere else. A simple size check catches most of these wrong positions.
- A model has to see what it should ignore. The first one had only been shown cubes and called a teal block a green cube. Now the training images contain many other objects, and a check of the height catches the rest.
- The finger position is a poor sign of a successful grasp. Looking at the table after the lift is a better one.

## Next

- Task 4 with cameras: two arms, and cubes behind doors.

## Tech

ROS 2 Humble · MoveIt 2 · Ignition Gazebo Fortress · YOLOv8n-OBB (Ultralytics) · ONNX Runtime · Python · Docker · Universal Robots UR5e · Robotiq 2F-140

---

> **Code:** the source code is kept in a private repository. It is available on request for interviews and technical discussions.
