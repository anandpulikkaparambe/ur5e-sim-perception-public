# Task 3: from a shelf, with three cameras

[← Overview](../README.md)

![Task 3](../media/task3_shelf_three_cameras.gif)

*2x speed. [Video at normal speed](../videos/task3_shelf.mp4). Right: the front, wrist and overhead cameras (top to bottom).*

Four cubes lie in the racks of a shelf. The overhead camera cannot look in there, so a third camera stands in front of it.

1. **Front camera:** sees all racks at once. YOLOv8 marks the front of each cube, and the depth image gives its position and rotation.
2. **Wrist camera:** measures the cube again from close by. It also searches the racks for cubes that the front camera misses.
3. There is a rack above every cube, so the gripper goes in horizontally: straight in, close, 2 cm up, straight out.
4. **Overhead camera:** checks that all cubes are in the bin. Missing ones are tried once more.

## Results

| Test | Result |
|---|---|
| Four cubes in random places and slightly turned, 16 runs | 15 runs with all four in the bin, 63 of 64 cubes |

A run takes 97 to 171 s. Success was judged with Gazebo's positions. At its first look the front camera found all cubes
in every run. In the first 10 runs it was 0.7 mm (median) off, and the wrist camera 0.3 mm. Before the fixes to the software, 9 of 12
runs succeeded. In the run that failed, the arm stopped on the way to the bin for a reason
that was not found, and let go of the cube there. It now keeps the cube and plans again. This has not happened again, so
that part is untested; the last 6 of the 16 runs were done with it.

## What I learned

- A camera that is always busy can spoil another one: while YOLOv8 was working, the poses of the arm came too late and images of the wrist camera were thrown away. Giving the poses their own node fixed it.
- The model was less sure about a view that was not in its training images. Knowing where cubes can lie (on a rack) made it safe to accept less certain detections.

## Limits

- The arm reaches only a part of the shelf, about 65 cm wide. The tests were done there.
- The place and shape of the shelf are known and not measured.
- Finding a way around the shelf to the bin can take up to 30 s.
