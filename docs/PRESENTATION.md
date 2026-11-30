# HarborTune

## Parallel Simulation for Harbor Entrance Resilience Screening

HarborTune is a C++17 scientific-computing prototype that compares simplified
breakwater entrances under long-wave conditions. It combines numerical
simulation, OpenMP parallel computing, verification, and scientific
visualization.

<p align="center">
  <img src="images/wave_elevation.gif" width="760" alt="Long-wave simulation through a breakwater entrance into the protected harbor region">
</p>

## Overview

A breakwater can reduce the wave energy entering a harbor, but its opening
creates a tradeoff. A narrower entrance may lower the water-surface response
inside the harbor while producing faster currents through the opening.

**Research question:** How do entrance position and width affect protected
harbor elevation, entrance current speed, and transmitted wave energy?

| Design variable | Cases |
|---|---:|
| Entrance position | 5 |
| Entrance width | 3 |
| Incident-wave scenario | 4 |
| **Total simulations** | **60** |

The goal is to compare designs consistently across all four wave scenarios, not
to claim that one layout is universally safe for a real harbor.

## Methodology

HarborTune uses the two-dimensional **linear shallow-water equations**:

$$
\frac{\partial \eta}{\partial t}
+ H\left(\frac{\partial u}{\partial x}
+ \frac{\partial v}{\partial y}\right)=0,
$$

$$
\frac{\partial u}{\partial t}
+ g\frac{\partial \eta}{\partial x}=-ru,
\qquad
\frac{\partial v}{\partial t}
+ g\frac{\partial \eta}{\partial y}=-rv.
$$

Here, $\eta$ is water-surface displacement, $u$ and $v$ are depth-averaged
horizontal velocities, $H$ is constant water depth, $g$ is gravitational
acceleration, and $r$ is a damping coefficient.

The equations are appropriate for an **idealized long-wave screening study**:
they capture propagation and reflection while keeping the model small enough to
implement, verify, and evaluate within the course schedule.

The computational workflow is:

1. Discretize the equations on a two-dimensional grid using a first-order
   finite-volume Rusanov flux.
2. Select the time step from a CFL stability restriction.
3. Represent breakwaters as rigid, impermeable grid cells.
4. Measure peak protected elevation, entrance speed, and protected-region
   energy for each case.
5. Evaluate the 60 independent cases with OpenMP dynamic scheduling.
6. Verify wave speed, numerical stability, mirror symmetry, grid sensitivity,
   and sequential-parallel agreement.

## Preliminary Results

All six automated verification checks passed. The measured wave speed was
**14.149 m/s**, compared with the theoretical value of **14.007 m/s**, giving a
**1.01% relative error**. Sequential and OpenMP runs produced matching recorded
metrics.

Under the predefined worst-case composite score, the **center/narrow** entrance
ranked first. Relative to the center/medium reference, its worst normalized peak
elevation decreased to **0.731**, while its worst normalized entrance speed
increased to **1.289**. This supports the expected elevation-current tradeoff:
reducing interior wave motion can concentrate flow through the entrance.

<table>
  <tr>
    <td width="50%"><img src="images/design_score_heatmap.png" alt="Heatmap comparing robust scores for entrance positions and widths"></td>
    <td width="50%"><img src="images/elevation_current_tradeoff.png" alt="Tradeoff between protected-harbor elevation and entrance current speed"></td>
  </tr>
  <tr>
    <td align="center"><strong>Robust design score</strong></td>
    <td align="center"><strong>Elevation-current tradeoff</strong></td>
  </tr>
</table>

The full sweep achieved **3.13x speedup with eight OpenMP threads** on the
reference machine. Performance improved as threads were added, although
efficiency decreased because of scheduling overhead, memory contention, and the
finite number of simulation cases.

![OpenMP runtime and strong scaling](images/openmp_scaling.png)

## Conclusions and Future Work

HarborTune demonstrates that a compact scientific-computing prototype can
connect a mathematical model, numerical discretization, parallel experiments,
verification, and visualization in one reproducible workflow. The preliminary
results show that harbor screening is a multi-objective problem: a layout that
reduces water elevation may also increase entrance currents.

The current prototype is intentionally idealized. It assumes constant depth,
small-amplitude waves, rigid structures, and simplified geometry. It is not a
tsunami forecasting system or an engineering certification tool.

Future extensions could make the prototype more realistic by adding:

- spatially varying bathymetry and site-specific harbor geometry;
- nonlinear shallow-water physics, wetting, drying, and inundation;
- higher-order numerical methods and uncertainty analysis;
- additional design variables and multi-objective optimization; and
- MPI, GPU, or hybrid parallelism for larger parameter studies.

These extensions would preserve HarborTune's screening workflow while moving
the model toward larger and more realistic coastal-engineering experiments.

---

<details>
<summary><strong>One-minute speaking outline</strong></summary>

1. **Overview:** HarborTune studies the tradeoff between reducing waves inside
   a harbor and avoiding strong currents at the entrance.
2. **Methodology:** We solve the linear shallow-water model with a finite-volume
   method and run 60 independent cases with OpenMP.
3. **Preliminary results:** All verification checks passed; center/narrow ranked
   first but showed a current-speed penalty; eight threads gave 3.13x speedup.
4. **Conclusion:** The prototype demonstrates modeling, parallel computing,
   verification, and visualization. Future work can add realistic bathymetry,
   nonlinear physics, optimization, and larger parallel systems.

</details>
