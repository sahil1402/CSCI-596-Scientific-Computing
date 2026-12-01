# HarborTune

**Parallel Simulation for Harbor Entrance Resilience Screening**

HarborTune is a C++17 prototype that compares simplified breakwater entrances
using numerical simulation, OpenMP parallel computing, and scientific
visualization.

<p align="center">
  <img src="images/wave_elevation.gif" width="720" alt="Long-wave simulation through a breakwater entrance into a protected harbor region">
</p>

## Overview

A breakwater reduces waves entering a harbor, but its opening creates a
tradeoff. A narrow entrance may lower the waves inside the harbor while
producing faster currents at the opening.

**Research question:** How do entrance position and width affect water
elevation, entrance current speed, and transmitted wave energy?

| Entrance positions | Entrance widths | Wave scenarios | Total simulations |
|:---:|:---:|:---:|:---:|
| 5 | 3 | 4 | **60** |

## Methodology

We model long-wave motion using the two-dimensional linear shallow-water
equations:

<p align="center">
  <img src="images/shallow_water_equations.png" width="650" alt="Two-dimensional linear shallow-water equations used by HarborTune">
</p>

- **eta** represents water-surface displacement.
- **u** and **v** represent horizontal water velocity.
- **H** is water depth, **g** is gravity, and **r** represents damping.

This simplified model captures long-wave propagation and reflection without
claiming to reproduce every process in a real tsunami or harbor.

The equations are solved with a **finite-volume Rusanov method** and a
**CFL-controlled time step**. Breakwaters are represented as rigid barriers.
The 60 independent simulations are distributed across CPU threads using
**OpenMP dynamic scheduling**.

## Preliminary Results

- All **six verification checks passed**.
- Measured wave speed was **14.149 m/s**, compared with the theoretical value
  of **14.007 m/s**: a **1.01% relative error**.
- The **center/narrow** entrance ranked first under the predefined robust score.
- It reduced normalized peak elevation to **0.731**, but increased normalized
  entrance speed to **1.289**, confirming the expected tradeoff.
- The full sweep achieved **3.13x speedup with eight OpenMP threads**.

<table>
  <tr>
    <td width="50%"><img src="images/design_score_heatmap.png" alt="Heatmap comparing harbor entrance design scores"></td>
    <td width="50%"><img src="images/elevation_current_tradeoff.png" alt="Tradeoff between water elevation and entrance current speed"></td>
  </tr>
  <tr>
    <td align="center"><strong>Design comparison</strong></td>
    <td align="center"><strong>Elevation-current tradeoff</strong></td>
  </tr>
</table>

## Conclusions and Future Work

HarborTune demonstrates a complete scientific-computing workflow: mathematical
modeling, numerical simulation, parallel experiments, verification, and
visualization. The preliminary results show that reducing waves inside the
harbor can create stronger entrance currents, so the best design depends on
multiple measurements.

The current prototype uses constant depth, simplified geometry, and linear
wave physics. It is a **conceptual screening tool**, not a real-harbor safety or
tsunami forecasting system.

Future versions could add:

- realistic bathymetry and harbor geometry;
- nonlinear waves, wetting, drying, and inundation;
- higher-order numerical methods and design optimization; and
- MPI or GPU acceleration for larger experiments.
