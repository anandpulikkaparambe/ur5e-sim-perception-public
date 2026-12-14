# Task 3: from a shelf, with three cameras

[← Overview](../README.md)

![Task 3](../media/task3_shelf_three_cameras.gif)

*2x speed. [Video at normal speed](../videos/task3_shelf.mp4). Right: the front, wrist and overhead cameras (top to bottom).*

Four cubes lie in the racks of a shelf. The overhead camera cannot look in there, so a third camera stands in front of it.

1. **Front camera:** sees all racks at once. YOLOv8 marks the front of each cube, and the depth image gives its position and rotation.
2. **Wrist camera:** measures the cube again from close by. It also searches the racks for cubes that the front camera misses.
3. There is a rack above every cube, so the gripper goes in horizontally: straight in, close, 2 cm up, straight out.
4. **Overhead camera:** checks that all cubes are in the bin. Missing ones are tried once more.

## What the arm does, step by step

| Step | Planner | What was used in the first 16 runs |
|---|---|---|
| Move in front of the cube | PTP, if blocked over or around | 42 direct, 5 over, 17 around with RRTConnect |
| Reach in, 12 cm | LIN, 10 % speed | 64 straight lines |
| Lift, 2 cm | LIN, 5 % speed | 64 straight lines |
| Pull out, up to 16 cm | LIN, 10 % speed | 64 straight lines |
| Carry to the bin | PTP, if blocked over or around | 49 direct, 4 over, 10 around with RRTConnect |

One carry is missing: there the arm stopped, see the results. So about 7 of 10 of these free moves were direct. In a successful run the path was 29 to 51 rad long, all joints together. The planners are
explained in the [overview](../README.md#which-planner-does-what).

## An example with real numbers

The yellow cube of the last test run. The wrist camera measured its centre at (0.614, 0.431, 1.228) m, and it was turned by $\theta$ = 11.4°.
With the gripper pointing horizontally into the shelf, the flange of the arm has to be at the distance $d$ in front of the cube:

```math
x = x_c - d \cos\theta \qquad y = y_c - d \sin\theta
```

| Point | $d$ | Flange at (x, y, z) |
|---|---|---|
| In front of the cube | 0.20 + 0.12 m | (0.300, 0.368, 1.228) |
| Grasp (the gripper is 0.20 m long up to the middle of the cube) | 0.20 m | (0.418, 0.391, 1.228) |
| Lifted | 0.20 m | (0.418, 0.391, 1.248) |
| Pulled out | 0.20 + 0.16 m | (0.261, 0.360, 1.248) |

- **Does the cube fit between the fingers?** They open 140 mm. A cube that is 12° out of line is 57 × (cos 12° + sin 12°) = 68 mm wide, so it fits,
  and the fingers turn it straight when they close.
- **Do four cubes fit into the bin?** Each one is dropped 42 mm from the middle in x and y. That leaves 84 - 57 = 27 mm between two cubes and
  90 - 42 - 28.5 = 19.5 mm to the wall, if they fall straight.
- **How long does reaching in take?** 12 cm at 0.1 m/s with 0.225 m/s²: 0.12 / 0.1 + 0.1 / 0.225 = 1.6 s.

## Results

| Test | Result |
|---|---|
| Four cubes in random places and slightly turned, 16 runs | 15 runs with all four in the bin, 63 of 64 cubes |
| The same with the changes from task 4, 6 runs | 6 runs with all four in the bin, 24 of 24 cubes |

A run takes 97 to 171 s. Success was judged with Gazebo's positions. At its first look the front camera found all cubes
in every run. In the first 10 runs it was 0.7 mm (median) off, and the wrist camera 0.3 mm. Before the fixes to the software, 9 of 12
runs succeeded. In the run that failed, the arm stopped on the way to the bin and let
go of the cube there. The likely reason showed up in [task 4](../task4_doors/README.md): the cube can hit the rim of the bin. It is
now carried 4 cm higher and the bin is planned 2 cm larger. The 6 runs after that change all succeeded.

## What I learned

- A camera that is always busy can spoil another one: while YOLOv8 was working, the poses of the arm came too late and images of the wrist camera were thrown away. Giving the poses their own node fixed it.
- The model was less sure about a view that was not in its training images. Knowing where cubes can lie (on a rack) made it safe to accept less certain detections.

## Limits

- The arm reaches only a part of the shelf, about 65 cm wide. The tests were done there.
- The place and shape of the shelf are known and not measured.
- Finding a way around the shelf to the bin can take up to 30 s.
