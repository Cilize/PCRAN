# PCRAN: Predictive Crowd-Risk-Aware Navigation

Animated trajectories of **PCRAN** (Predictive Crowd-Risk-Aware Navigation)
flying 4 UAVs to their goals in time-varying crowd environments. Each
animation is a deterministic replay of one evaluation episode in which
**all 4 UAVs reach their goals**.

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

## Trajectories

All episodes use the same configuration: risk-priced routing replanned every
4 steps with a CNN 12-step crowd-risk forecast (planning layer), a learned
MAPP cooperative controller (control layer), and CBF-QP action correction
(safety layer).

![Trajectory 1](gifs/traj_gif_ep89.gif)

![Trajectory 2](gifs/traj_gif_ep15.gif)

![Trajectory 3](gifs/traj_gif_ep10.gif)

![Trajectory 4](gifs/traj_gif_ep16.gif)

![Trajectory 5](gifs/traj_gif_ep58.gif)

## Notes

- Animations are 8 fps; each ends with a short hold showing the complete
  trajectories.
- High-risk flight steps are counted with the same protocol as the paper's
  evaluation: instantaneous crowd risk above 0.2 per active flight step.
