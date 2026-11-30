# HarborTune

**Parallel screening of breakwater entrances for long-wave resilience**

HarborTune is a C++17 scientific-computing project that compares simplified
harbor entrances under long-wave conditions. It combines numerical simulation,
OpenMP parallel computing, verification, and scientific visualization for
**CSCI 596: Scientific Computing and Visualization**.

<p align="center">
  <img src="docs/images/wave_elevation.gif" width="780" alt="HarborTune simulation of a long wave passing through a breakwater entrance into the protected harbor region">
</p>

> **Scope:** HarborTune is an educational design-screening model. It is not a
> tsunami forecasting system, construction recommendation, or safety
> certification for a real harbor.

## Project in one minute

| | High-level summary |
|---|---|
| **Problem** | A narrow harbor entrance may reduce wave penetration but create stronger currents. How do entrance position and width change this tradeoff? |
| **Method** | Solve the two-dimensional linear shallow-water model with a finite-volume Rusanov method; compare 15 layouts under four waves; evaluate the 60 cases with OpenMP. |
| **Measurements** | Peak protected-harbor elevation, maximum entrance speed, transmitted wave energy, numerical verification, and parallel runtime. |
| **Expected outcome** | Identify layouts that balance lower interior wave activity against entrance-current penalties, while demonstrating reproducible parallel scientific computing. |

## Experiment at a glance

| 5 entrance positions | 3 entrance widths | 4 wave scenarios | 60 simulations |
|:---:|:---:|:---:|:---:|
| left to right | narrow to wide | 3 periodic + 1 pulse | OpenMP parameter sweep |

Each geometry-wave combination is independent. HarborTune therefore distributes
the cases across CPU threads with OpenMP dynamic scheduling and compares the
parallel runtime with a sequential baseline.

## Reference result

The checked reference run passed all six verification checks. Under the
predefined worst-case composite score, the **center/narrow** entrance ranked
first. Relative to the center/medium reference, it reduced worst normalized
peak elevation to **0.731**, while worst normalized entrance speed increased to
**1.289**. This is the central tradeoff HarborTune is designed to reveal.

The 60-case sweep achieved **3.13x speedup with eight OpenMP threads** on the
reference machine. These results describe the controlled numerical experiment,
not a real harbor.

<table>
  <tr>
    <td width="50%"><img src="docs/images/design_score_heatmap.png" alt="Heatmap comparing robust scores for harbor entrance positions and widths"></td>
    <td width="50%"><img src="docs/images/elevation_current_tradeoff.png" alt="Plot showing the tradeoff between protected-harbor elevation and entrance current speed"></td>
  </tr>
  <tr>
    <td align="center"><strong>Design comparison</strong></td>
    <td align="center"><strong>Elevation-current tradeoff</strong></td>
  </tr>
</table>

## Scientific-computing workflow

1. **Model:** represent long-wave motion with the two-dimensional linear
   shallow-water equations in an idealized constant-depth harbor.
2. **Discretize:** use a first-order finite-volume Rusanov flux with a
   CFL-controlled time step.
3. **Experiment:** evaluate five entrance positions, three widths, and four
   incident-wave cases.
4. **Parallelize:** schedule the 60 independent simulations with OpenMP.
5. **Verify:** test wave speed, stability, symmetry, grid sensitivity, and
   sequential-parallel agreement.
6. **Visualize:** generate animations, design heatmaps, tradeoff plots, and
   strong-scaling figures.

Detailed equations, boundary conditions, scoring rules, and assumptions are in
[the methodology](docs/METHODOLOGY.md).

## Verification and performance

The reference run produced:

- measured wave speed of 14.149 m/s versus 14.007 m/s theoretical speed
  (1.01% relative error);
- finite and bounded numerical states;
- matching results for mirrored layouts;
- exact agreement between sequential and OpenMP metrics; and
- a documented three-level grid-refinement study.

![OpenMP runtime and strong scaling](docs/images/openmp_scaling.png)

The complete verification tables, rankings, interpretation, and limitations
are documented in [Reference Results](docs/RESULTS.md).

## Build and reproduce

### Requirements

- C++17 compiler;
- GNU Make or CMake 3.16+;
- OpenMP runtime; and
- Python 3.9+ with packages from `requirements.txt` for plots and animation.

On macOS with Apple Clang, install `libomp` with Homebrew. A recent GCC
installation on Linux normally provides OpenMP support.

### Quick start

```bash
python3 -m pip install -r requirements.txt
make
make test
THREADS=8 scripts/run_demo.sh
```

The demo builds the project, runs tests, executes the design sweep and
verification, benchmarks OpenMP scaling, and generates figures and an
animation.

### Individual commands

```bash
# Inspect the predefined layouts and wave cases
./bin/harbortune list

# Run one simulation and save snapshots
./bin/harbortune simulate \
  --position center --width medium --wave pulse \
  --snapshots 40 --output results/data/simulation

# Run the complete parallel experiment
./bin/harbortune sweep --threads 8 --output results/data/sweep

# Run scientific verification
./bin/harbortune verify --output results/data/verification

# Measure strong scaling
./bin/harbortune benchmark \
  --threads 1,2,4,8 --repetitions 3 \
  --output results/data/benchmark.csv
```

A sequential fallback can be built with `make NO_OPENMP=1`. An optional CMake
build is also available:

```bash
cmake -S . -B build
cmake --build build
```

## Repository guide

```text
include/harbortune/   C++ public interfaces
src/                  solver, geometry, experiments, verification, and CLI
tests/                automated C++ regression tests
scripts/              reproducible runs, analysis, plots, and animation
config/               documented 60-case experiment matrix
docs/                 methodology, results, reproducibility, and presentation
results/              generated data, figures, and animations
specs/                proposal and project-planning material
```

## Project limitations

HarborTune assumes constant depth, small-amplitude waves, depth-averaged
velocity, idealized geometry, and rigid reflecting structures. It does not
model real bathymetry, nonlinear breaking, wetting and drying, inundation,
sediment, debris, tides, structural loads, vessel motion, or construction
constraints. Rankings apply only to the documented numerical experiment.

## Documentation

- [One-minute presentation guide](docs/PRESENTATION.md)
- [Numerical and experimental methodology](docs/METHODOLOGY.md)
- [Reference results](docs/RESULTS.md)
- [Reproducibility guide](docs/REPRODUCIBILITY.md)
- [Project proposal](specs/HarborTune.md)
- [Raw reference tables](docs/reference_results/)

## References

1. R. J. LeVeque, *Finite Volume Methods for Hyperbolic Problems*, Cambridge
   University Press, 2002.
2. OpenMP Architecture Review Board,
   [OpenMP API Specifications](https://www.openmp.org/specifications/).
3. NOAA Center for Tsunami Research,
   [Tsunami Modeling and Research](https://nctr.pmel.noaa.gov/model.html).
4. NOAA Center for Tsunami Research,
   [Benchmark Problems](https://nctr.pmel.noaa.gov/benchmark/index.html).
