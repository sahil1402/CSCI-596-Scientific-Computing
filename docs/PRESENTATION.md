# One-Minute Presentation Guide

The presentation must be delivered directly from the GitHub repository. Keep
the README open at the top before your turn and use only one controlled scroll.

## Screen sequence

| Time | What to show | What to explain |
|---:|---|---|
| 0-8 s | Repository title and animation | Introduce the project and the harbor-design problem. |
| 8-22 s | Project in one minute | State the problem, numerical method, and measured outputs. |
| 22-34 s | Experiment at a glance | Explain the 5 x 3 x 4 design matrix and 60 independent simulations. |
| 34-51 s | Reference result and two figures | Describe the elevation-current tradeoff and center/narrow reference result. |
| 51-60 s | Scientific-computing workflow | Close with OpenMP, verification, visualization, and project scope. |

## Spoken script

> Hello, we are presenting HarborTune, a C++ scientific-computing project for
> screening simplified breakwater entrances. The problem is that a narrow
> entrance may reduce waves inside a harbor but create stronger currents at the
> opening. We solve a two-dimensional linear shallow-water model with a
> finite-volume method and compare five entrance positions, three widths, and
> four wave scenarios. That gives 60 independent simulations, which we evaluate
> in parallel with OpenMP. We measure protected-harbor elevation, entrance
> speed, and transmitted wave energy. In our reference run, the center-narrow
> layout had the best robust score, but its lower elevation came with a current
> penalty, demonstrating the expected tradeoff. The implementation also passes
> wave-speed, stability, symmetry, refinement, and parallel-consistency checks.
> HarborTune is an educational screening model, not a real-harbor safety tool.

The script is approximately 125 words. Practice it at a steady pace and aim to
finish in 55 to 58 seconds rather than exactly at the one-minute limit.

## Short outline to memorize

1. **Problem:** entrance geometry creates a wave-protection versus current-speed
   tradeoff.
2. **Method:** linear shallow-water model, finite-volume solver, and OpenMP.
3. **Experiment:** 15 layouts times four waves equals 60 simulations.
4. **Result:** center/narrow ranked first in the reference run, with lower
   elevation but higher entrance speed.
5. **Evidence:** six verification checks, visualizations, and 3.13x speedup at
   eight threads.
6. **Scope:** conceptual screening only, not engineering certification.

## Likely follow-up questions

**Why use the linear shallow-water model?**

It is appropriate for an idealized long-wave screening study and keeps the
solver, verification, and parallel experiment achievable within the course.

**Why OpenMP?**

The 60 geometry-wave cases are independent, so they form a natural shared-memory
parallel parameter sweep.

**How do you know the solver is credible?**

The project checks theoretical wave speed, bounded states, mirror symmetry,
grid sensitivity, and agreement between sequential and parallel results.

**What does the best design mean?**

It is the lowest worst-case composite score in this controlled experiment. It
is not a recommendation for a real harbor.
