# PCRAN: Predictive Crowd-Risk-Aware Navigation

Animated trajectories of **PCRAN** (Predictive Crowd-Risk-Aware Navigation)
flying 4 UAVs to their goals in time-varying crowd environments. Every
animation below is a deterministic replay of one evaluation episode in which
**all 4 UAVs reach their goals**, so the comparison focuses purely on *how*
they fly — in particular, how much crowd they fly over.

## What you are seeing

- **Background (yellow→red)**: the *instantaneous* crowd-risk field at the
  current step — the crowd moves and grows over time, so the field animates.
- **Grey polygons**: static obstacles (circumradius 0.10–0.20 in a [-1, 1]²
  arena).
- **Colored trails**: each UAV's trajectory, drawn up to the current step and
  ending when that UAV reaches its goal.
- **Dark-red open circles**: flight steps with instantaneous crowd risk above
  0.2 ("high-risk flight steps") — the crowd-exposure proxy used for
  evaluation. The fewer circles, the less time spent over the crowd.
- **Large dot**: current position; **star**: goal (dimmed once reached).

All methods share the same scenario stream, the same safety layer (CBF-QP
action correction) and greedy (no-exploration) control; they differ only in
the routing layer, as described below.

---

## 1. PCRAN (ours) — `gifs/pcran/`

Routing is replanned **every 4 steps** and priced by a **CNN forecast of the
crowd-risk field 12 steps ahead**, so UAVs steer away from where the crowd
*will be*, not where it is now.

<p align="center">
  <img src="gifs/pcran\pcran_ep10.gif" width="390"> <img src="gifs/pcran\pcran_ep15.gif" width="390">
</p>

<p align="center">
  <img src="gifs/pcran\pcran_ep16.gif" width="390"> <img src="gifs/pcran\pcran_ep2.gif" width="390">
</p>

<p align="center">
  <img src="gifs/pcran\pcran_ep20.gif" width="390"> <img src="gifs/pcran\pcran_ep31.gif" width="390">
</p>

<p align="center">
  <img src="gifs/pcran\pcran_ep35.gif" width="390"> <img src="gifs/pcran\pcran_ep4.gif" width="390">
</p>

<p align="center">
  <img src="gifs/pcran\pcran_ep58.gif" width="390"> <img src="gifs/pcran\pcran_ep89.gif" width="390">
</p>## 2. Learning baselines: MAPP & MATD3 — `gifs/baselines/`

Crowd-blind controllers (MAPP / MATD3) with a passive length-only reference
route replanned every 10 steps. They reach the goals but routinely fly
across crowd regions — note the dense dark-red circles along the trails.

**MAPP**

<p align="center">
  <img src="gifs/baselines\mapp_ep14.gif" width="390"> <img src="gifs/baselines\mapp_ep2.gif" width="390">
</p>

<p align="center">
  <img src="gifs/baselines\mapp_ep26.gif" width="390"> <img src="gifs/baselines\mapp_ep4.gif" width="390">
</p>

<p align="center">
  <img src="gifs/baselines\mapp_ep7.gif" width="390">
</p>**MATD3**

<p align="center">
  <img src="gifs/baselines\matd3_ep14.gif" width="390"> <img src="gifs/baselines\matd3_ep2.gif" width="390">
</p>

<p align="center">
  <img src="gifs/baselines\matd3_ep24.gif" width="390"> <img src="gifs/baselines\matd3_ep29.gif" width="390">
</p>

<p align="center">
  <img src="gifs/baselines\matd3_ep32.gif" width="390">
</p>## 3. No forecast (snapshot pricing) — `gifs/no-forecast/`

Same controller and safety layer as PCRAN, but the route is priced with the
**current** crowd-risk snapshot instead of a 12-step forecast. This isolates
the value of *predicting* the crowd: routes avoid the crowd's present
position, yet get overtaken by it as it moves — several episodes below
(according to episode number, e.g. ep9, ep10, ep19) accumulate noticeably
more high-risk steps than their PCRAN counterparts above.

<p align="center">
  <img src="gifs/no-forecast\noforecast_ep10.gif" width="390"> <img src="gifs/no-forecast\noforecast_ep15.gif" width="390">
</p>

<p align="center">
  <img src="gifs/no-forecast\noforecast_ep16.gif" width="390"> <img src="gifs/no-forecast\noforecast_ep19.gif" width="390">
</p>

<p align="center">
  <img src="gifs/no-forecast\noforecast_ep2.gif" width="390"> <img src="gifs/no-forecast\noforecast_ep28.gif" width="390">
</p>

<p align="center">
  <img src="gifs/no-forecast\noforecast_ep31.gif" width="390"> <img src="gifs/no-forecast\noforecast_ep38.gif" width="390">
</p>

<p align="center">
  <img src="gifs/no-forecast\noforecast_ep4.gif" width="390"> <img src="gifs/no-forecast\noforecast_ep9.gif" width="390">
</p>## Notes

- Animations are 8 fps; each ends with a short hold showing the complete
  trajectories. Episode number, per-step arrival count and high-risk step
  count are shown in each title.
- High-risk flight steps are counted with the same protocol as the paper's
  evaluation: instantaneous crowd risk above 0.2 per active flight step.
