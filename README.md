# Algoanim

An interactive sorting algorithm visualizer built in C with OpenGL, GLUT, and
FreeType.

![Unsorted](https://public.denniscm.com/repositories/algoanim/unsorted.png)
![Sorted](https://public.denniscm.com/repositories/algoanim/sorted.png)

## Features

- Bubble sort, selection sort, quick sort, insertion sort.
- Real-time visualization with adjustable speed.
- Step-by-step mode for inspecting individual comparisons.
- Comparison counter.
- Configurable window size and bar dimensions.

## Build & Run

Requires OpenGL, GLUT, FreeType, and CMake.

```
mkdir build && cd build
cmake ..
make
```

### Options

```
./algoanim [WINDOW_WIDTH] [WINDOW_HEIGHT] [RECTANGLE_WIDTH] [SPACE_BETWEEN]
```

Defaults: 1920x1080, 5px bars, 1px spacing.

### Example

```
./algoanim 1920 1080 50 3
```

## Controls

| Key | Action |
|-----|--------|
| a/s | Select algorithm |
| u/d | Adjust speed |
| Enter | Run / Resume |
| p | Pause |
| q | Toggle step-by-step mode |
| r | Reset |

## References

Inspired by [15 Sorting Algorithms in 6 Minutes](https://www.youtube.com/watch?v=kPRA0W1kECg) by Timo Bingmann.

