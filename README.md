# UR5e pick and place with YOLOv8

A UR5e with a Robotiq 2F-140 gripper (in task 4 two of them) looks for coloured cubes with RGB-D cameras, picks the wanted one and drops it into a bin. It runs in Gazebo with ROS 2 and MoveIt 2. YOLOv8 finds the cubes, and the depth image gives their exact position.

| Task 1 | Task 2 |
|---|---|
| ![Task 1](media/task1_pick_and_place.gif) | ![Task 2](media/task2_obstacles.gif) |
| **Task 3** | **Task 4** |
| ![Task 3](media/task3_shelf_three_cameras.gif) | ![Task 4](media/task4_doors.gif) |

*Left in each animation: the simulation. Right: what YOLOv8 sees in the overhead camera (top) and the wrist camera (bottom); in tasks 3 and 4 in the front, wrist and overhead cameras (top to bottom). 2x speed (task 2: 4x, task 4: 8x). Videos at normal speed: [Task 1](videos/task1_pick_and_place.mp4) · [Task 2](videos/task2_obstacles.mp4) · [Task 3](videos/task3_shelf.mp4) · [Task 4](videos/task4_doors.mp4)*

This is the follow-up of [UR5e pick and place in simulation](https://github.com/anandpulikkaparambe/ur5e-sim-pick-and-place-public), where the cube positions came from the simulator. Its four tasks get cameras one by one:

| # | Task | Result |
|---|---|---|
| 1 | [Pick and place with two cameras](task1_pick_and_place/README.md) | 36 of 36 runs with random cube positions, all four colours |
| 2 | [Around obstacles](task2_obstacles/README.md) | 19 of 20 runs, no obstacle touched |
| 3 | [From a shelf](task3_shelf/README.md) | 21 of 22 runs with all four cubes in the bin, 87 of 88 cubes |
| 4 | [Two arms, and cubes behind doors](task4_doors/README.md) | 21 of 21 runs with random places of doors and cubes, 84 of 84 cubes in the bin, all doors closed |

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

1. **Two cameras.** One hangs from a tripod above the table and sees everything. One sits on the gripper and looks at the cube from close by, also where the arm blocks the view from above. For the shelf, a third one looks at the racks from the front. It also finds the doors and measures how far they are open.
2. **YOLOv8 with rotated boxes** marks the top face of each cube (in the shelf its front) and gives its colour. It runs on the CPU.
3. **The depth image** gives the height, position and rotation of that face. Boxes that do not have the size of a cube are dropped.
4. **Obstacles** are not learned. Everything else that stands on the table in the depth image is one.
5. **Short arm paths.** MoveIt 2 plans a direct move if it is free, and a way around if not. The table, the bin, the other cubes and the tripod are obstacles.
6. **Did it work?** The cameras check that the cube was lifted and that it is in the bin. In the tests, Gazebo's positions confirmed it.

The training images come from the simulation and label themselves: 3556 for training and 338 for validation. The model knows ten cube colours (mAP50 0.96 over all, 0.99 for the four used here; white is the weakest with 0.77).

## Which planner does what

For every move the arm first tries the simplest path. Only if something is in the way it looks for a longer one.

| Order | Planner | Path | Used for |
|---|---|---|---|
| 1 | **Pilz PTP** | all joints start and stop together, the shortest way in joint angles | free moves: to the cube, to the bin |
| 1 | **Pilz LIN** | the gripper moves on a straight line | the last centimetres to the cube, lifting, pulling out |
| 2 | **Several PTP moves** | up, across and down again | going over an obstacle |
| 2 | **OMPL RRTConnect** | two random search trees, one from the start and one from the goal, grow until they meet | going around an obstacle |

If the direct path is blocked, the arm plans one way over the obstacle and up to four with RRTConnect for each of the nearest
targets, and takes the **shortest** one. RRTConnect is random, so one plan alone can be a long detour. A straight line
next to a cube is never replaced by a random path.

**Inverse kinematics:** KDL (numerical). It is started from up to 8 different arm poses, because the UR5e can reach most points
in several ways. The solution closest to the current pose is tried first.

## The calculations

**1. From a pixel to a point in the world.** The focal length in pixels comes from the image width $w$ and the opening angle of the
camera. With it, the pixel $(u, v)$ and its depth $Z$ give a point, and the pose $(R, t)$ of the camera turns it into world coordinates:

```math
f = \frac{w/2}{\tan(\mathrm{fov}/2)} \qquad
p_{cam} = Z \left( \frac{u - c_x}{f},\ \frac{v - c_y}{f},\ 1 \right) \qquad
p_{world} = R \, p_{cam} + t
```

| Camera | Width, opening angle | $f$ | Distance to the cube's face | One pixel is |
|---|---|---|---|---|
| Overhead | 1280 px, 1.15 rad | 988 px | 1.14 m (on the table) | 1.16 mm |
| Front (task 3) | 1280 px, 1.05 rad | 1105 px | 1.52 m (lowest rack) | 1.38 mm |
| Wrist | 640 px, 1.2 rad | 468 px | 0.25 m (before the grasp) | 0.54 mm |

This is why the wrist camera has the last word, although it has fewer pixels.

**2. From the face to the centre of the cube.** The camera only sees a face. The centre is half a cube (57 mm / 2 = 28.5 mm) behind it.
The measured face must be 57 mm wide, within 12 %. If it is partly hidden, the YOLO box is used, and that may be 25 % off (43 to 71 mm).
Everything else is dropped. Each position is the median of three images.

**3. Rotation.** A cube looks the same every 90°, so the gripper never has to turn by more than 45°:

```math
\mathrm{turn} = \left( (\mathrm{angle} + 45^\circ) \bmod 90^\circ \right) - 45^\circ \qquad \text{for example } 80^\circ \rightarrow -10^\circ
```

**4. Length of a path.** All paths are compared by how far the joints turn, summed over the points $q_i$ of the path:

```math
L = \sum_i \lVert q_{i+1} - q_i \rVert
```

**5. Is the path free?** MoveIt only checks the points of a path, and in a fast move they can be 9 cm apart at the gripper. So
the space between them is checked too, every 0.02 rad. At the full reach of the UR5e (0.85 m), one joint then moves the hand by at most
0.02 × 0.85 m = 17 mm between two checks.

**6. Time of a move.** A joint speeds up, keeps its speed and brakes. With the angle $\Delta q$, speed $v$ and acceleration $a$:

```math
T = \frac{\Delta q}{v} + \frac{v}{a}
```

The joint limits are set to 180°/s and 6 rad/s². Free moves use 30 % of that ($v$ = 0.94 rad/s, $a$ = 1.8 rad/s²), so 1.5 rad take 2.1 s. With a
cube in the gripper it is 15 %, and the same angle takes 3.7 s.

**7. What an obstacle hides (task 2).** The overhead camera hangs $H$ = 1.2 m above the table. An obstacle of height $h$ at the distance $d$
from the point below the camera hides the table up to

```math
d_{hidden} = d \, \frac{H}{H - h}
```

A 30 cm high pillar at 0.30 m hides everything behind it up to 0.40 m. The wrist camera searches there.

## What I learned

- One camera above the table is not enough: the arm hides the cube just when it matters. A second camera on the wrist sees it from there.
- YOLO is good at saying what and roughly where, the depth image at saying exactly where. Measuring the face in the depth image removed a rotation error of 3°.
- A cube that is half hidden looks like a smaller cube somewhere else. A simple size check catches most of these wrong positions.
- A model has to see what it should ignore. The first one had only been shown cubes and called a teal block a green cube. Now the training images contain many other objects, and a check of the height catches the rest.
- The finger position is a poor sign of a successful grasp. Looking at the table after the lift is a better one.

## Tech

ROS 2 Humble · MoveIt 2 · Ignition Gazebo Fortress · YOLOv8n-OBB (Ultralytics) · ONNX Runtime · Python · Docker · Universal Robots UR5e · Robotiq 2F-140

---

> **Code:** the source code is kept in a private repository. It is available on request for interviews and technical discussions.
