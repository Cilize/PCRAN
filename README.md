# CR-MAPP Trajectory Animations

Animated trajectories of **CR-MAPP** (Crowd-Risk-aware Multi-Agent Path Planning)
flying 4 UAVs to their goals in time-varying crowd environments. Each animation
is a deterministic replay of one evaluation episode in which **all 4 UAVs reach
their goals**.

## What you are seeing

- **Background (yellow→red)**: the *instantaneous* crowd-risk field at the
  current step — the crowd moves and grows over time, so the field animates.
- **Grey polygons**: static obstacles (circumradius 0.10–0.20 in a [-1, 1]²
  arena).
- **Colored trails**: each UAV's trajectory, drawn up to the current step and
  ending when that UAV reaches its goal.
- **Dark-red open circles**: flight steps with instantaneous crowd risk above
  0.2 ("high-risk flight steps") — the crowd-exposure proxy used for
  evaluation.
- **Large dot**: current position; **star**: goal (dimmed once reached).

## Episodes

All episodes use the same configuration: risk-priced routing replanned every
4 steps with a CNN 12-step crowd-risk forecast (planning layer), a learned
MAPP cooperative controller (control layer), and CBF-QP action correction
(safety layer).

| Episode | All-arrived at step | Per-UAV arrival steps | High-risk steps |
|:-------:|:-------------------:|:---------------------:|:---------------:|
| 89 | 38 | 38 / 8 / 10 / 5 | 1 / 57 (1.8%) |
| 15 | 32 | 32 / 25 / 5 / 4 | 2 / 62 (3.2%) |
| 10 | 36 | 11 / 36 / 12 / 15 | 6 / 70 (8.6%) |
| 16 | 31 | 20 / 7 / 31 / 11 | 6 / 65 (9.2%) |
| 58 | 39 | 39 / 14 / 13 / 4 | 5 / 66 (7.6%) |

### Episode 89

![Episode 89](gifs/traj_gif_ep89.gif)

### Episode 15

![Episode 15](gifs/traj_gif_ep15.gif)

### Episode 10

![Episode 10](gifs/traj_gif_ep10.gif)

### Episode 16

![Episode 16](gifs/traj_gif_ep16.gif)

### Episode 58

![Episode 58](gifs/traj_gif_ep58.gif)

## Notes

- Animations are 8 fps; each ends with a short hold showing the complete
  trajectories.
- Statistics in the table (high-risk steps) use the same protocol as the
  paper's evaluation: instantaneous crowd risk above 0.2 per active flight
  step.
