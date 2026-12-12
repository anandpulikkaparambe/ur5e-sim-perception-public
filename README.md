# UR5e pick and place with YOLOv8

A UR5e with a Robotiq 2F-140 gripper looks for coloured cubes with two RGB-D cameras, picks the wanted one and drops it into a bin. It runs in Gazebo with ROS 2 and MoveIt 2. YOLOv8 finds the cubes, and the depth image gives their exact position.

![Task 1: the scene, the overhead camera and the wrist camera](media/task1_pick_and_place.gif)

*Left: the simulation. Right: what YOLOv8 sees in the overhead camera (top) and the wrist camera (bottom). 2x speed, [video at normal speed](videos/task1_pick_and_place.mp4).*

This is the follow-up of [UR5e pick and place in simulation](https://github.com/anandpulikkaparambe/ur5e-sim-pick-and-place-public), where the cube positions came from the simulator. Its four tasks get cameras one by one:

| # | Task | Result |
|---|---|---|
| 1 | [Pick and place with two cameras](task1_pick_and_place/README.md) | 36 of 36 runs with random cube positions, all four colours |
| 2 | Around obstacles | planned |
| 3 | From a shelf | planned |
| 4 | Two arms and doors | planned |

## How accurate are the cameras?

Compared with the true positions in Gazebo, over 59 random cube layouts with changing light and arm poses:

| | Overhead camera | Wrist camera |
|---|---|---|
| Visible cubes found | 163 of 165 | 77 of 77 |
| Wrong detections | 1 | 0 |
| Position error, median | 0.8 mm | 0.5 mm |
| Position error, worst | 12.9 mm | 0.7 mm |
| Rotation error, worst | 5.8° | 0.1° |

The overhead camera is less exact when the arm hides part of a cube, so the grasp uses the wrist camera. These are numbers from a simulation: its cameras have no noise and no calibration error, a real setup will be less accurate.

## How it works

1. **Two cameras.** One hangs from a tripod above the table and sees everything. One sits on the gripper and looks at the cube from close by, also where the arm blocks the view from above.
2. **YOLOv8 with rotated boxes** marks the top face of each cube and gives its colour. It runs on the CPU.
3. **The depth image** gives the height, position and rotation of that face. Boxes that do not have the size of a cube are dropped.
4. **Short arm paths.** MoveIt 2 plans a direct move if it is free, and a way around if not. The table, the bin, the other cubes and the tripod are obstacles.
5. **Did it work?** The cameras check that the cube was lifted and that it is in the bin. In the tests, Gazebo's positions confirmed it.

The training images come from the simulation and label themselves: 1126 for training and 146 for validation (mAP50 0.995, mAP50-95 0.977).

## What I learned

- One camera above the table is not enough: the arm hides the cube just when it matters. A second camera on the wrist sees it from there.
- YOLO is good at saying what and roughly where, the depth image at saying exactly where. Measuring the face in the depth image removed a rotation error of 3°.
- A cube that is half hidden looks like a smaller cube somewhere else. A simple size check catches most of these wrong positions.
- The finger position is a poor sign of a successful grasp. Looking at the table after the lift is a better one.

## Next

- Tasks 2 to 4 with cameras. The shelf needs a model that also knows the front faces of the cubes.
- Sort all cubes in one run.

## Tech

ROS 2 Humble · MoveIt 2 · Ignition Gazebo Fortress · YOLOv8n-OBB (Ultralytics) · ONNX Runtime · Python · Docker · Universal Robots UR5e · Robotiq 2F-140

---

> **Code:** the source code is kept in a private repository. It is available on request for interviews and technical discussions.
