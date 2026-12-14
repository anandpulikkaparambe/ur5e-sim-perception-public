# Task 4: two arms, and cubes behind doors

[← Overview](../README.md)

![Task 4](../media/task4_doors.gif)

*8x speed. [Video at normal speed](../videos/task4_doors.mp4). Right: the front, wrist and overhead cameras (top to bottom). The pink frames are the doors that the camera has found.*

Four cubes are in a shelf, each behind a door. The robots know neither where the doors are nor which cube is behind which door.

1. **Front camera:** finds the doors. Their handles stand out in the depth image, so this needs no training.
2. **Second arm:** holds the handle and moves it along its circle around the hinge. The door only moves because the gripper pulls it.
3. **Front camera:** is the door open far enough, and which cube is inside?
4. **First arm:** measures the cube again with its **wrist camera**, takes it out and drops it into the bin.
5. **Second arm:** pushes the door shut, because an open one stands in front of the next. The camera checks that it is closed.
6. **Overhead camera:** are all cubes in the bin?

Every path is checked against the shelf, the doors and the other arm. The arms work one after the other.

## The calculations

**The circle of the handle.** The handle is 22 cm beside and 5.75 cm in front of the hinge. If the door is open by the angle $\alpha$, the handle is at

```math
\begin{pmatrix} x \\ y \end{pmatrix} = \begin{pmatrix} x_{hinge} \\ y_{hinge} \end{pmatrix} +
\begin{pmatrix} \cos\alpha & -\sin\alpha \\ \sin\alpha & \cos\alpha \end{pmatrix}
\begin{pmatrix} -0.0575 \\ 0.22 \end{pmatrix}
```

The radius is $\sqrt{0.0575^2 + 0.22^2}$ = 0.227 m, so opening a door by 95° moves the handle by 38 cm. The arm goes through 32 points on this
circle. The inverse kinematics (KDL) is solved for one point after the other, each time starting from the last solution, so the arm cannot jump.

**A soft start and stop.** The speed follows a minimum jerk profile over $T$ = 4 s:

```math
s(t) = 10\left(\tfrac{t}{T}\right)^3 - 15\left(\tfrac{t}{T}\right)^4 + 6\left(\tfrac{t}{T}\right)^5
```

**How far is the door open?** The computer tries every angle from 0 to 112°. Each point of the door that is where the depth image says counts +1,
each point that the camera looks through counts -1. The best angle wins.

| Measured with the front camera | Median error | Largest error |
|---|---|---|
| Position of the hinge | 0.75 mm | 0.9 mm |
| Angle of the door | 0.1° | 0.7° |

## Results

| Test | Runs | Cubes in the bin | Doors closed |
|---|---|---|---|
| 15 random layouts, the ones that were used to find the problems below | 15 of 15 | 60 of 60 | all |
| 6 new random layouts | 6 of 6 | 24 of 24 | all |

The doors were moved sideways by up to 5 cm (7 arrangements), each with 3 random placings of the cubes. Success was judged with Gazebo's
positions. A run takes 448 to 673 s (median of the first 15: 506 s).

Each of these was also tried once: only one colour is wanted, a compartment is empty, the wanted cube is missing.

## What I learned

The first version managed 4 of the first 15 layouts. Looking at what the arm really did showed the reasons:

- **A gap of a few millimetres is not free space.** The cube hit the rim of the bin because the planner had used every millimetre.
- **A straight line can be impossible although both ends are reachable.** With a nearly straight elbow, the joints would have to turn extremely fast.
- **Push, do not pull, if pushing is enough.** Holding the handle to close a door went wrong now and then. Pushing it with closed fingers works.
- **Random tests find what a demo hides.** With the cubes and doors in their usual places, the first version had worked.

## Limits

- The arms work in turns, and a run takes 7.5 to 11 minutes.
- The shape of the doors and the shelf are known. The places of the doors and cubes are not.
- The doors must be closed at the start, and they have no lock.
