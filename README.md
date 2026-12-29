# Mechanical leg

**Optimization of Energy Consumption in Mechanical Leg Structures**<br>
Team project for MAE 598/494 Design Optimization, Arizona State University, fall 2018

A robot leg is modelled as two links with one motor at the hip and one at the knee. The project asks which motor torques move the leg to a set position with the least energy. All of the work is simulation in MATLAB.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="images/leg-dark.svg">
  <img src="images/leg-light.svg" width="620" alt="Two-link leg hanging from a hip motor. The goal position has the thigh 10 degrees from vertical and the knee bent 10 degrees.">
</picture>

The picture shows the goal used by the code in this repository.

## The problem

A leg wastes energy when one motor drives while the other brakes. This is called mechanical antagonism. The optimizer looks for torques that reach the goal and keep that waste low.

The leg follows the standard equations of motion for a two-link arm:

```
M(θ)·θ'' + C(θ, θ')·θ' + g(θ) = τ
```

`M` is inertia, `C` holds the terms that depend on speed, `g` is gravity and `τ` is the motor torque at each joint.

## Two methods

| | Sequential quadratic programming (SQP) | Generalized reduced gradient (GRG) |
|---|---|---|
| Start file | `callfun.m` | `genRedGra.m` |
| Chooses | 32 torques: 2 motors at 16 time steps of 0.05 s | Torque and speed of both joints at one moment |
| Solver | MATLAB `fmincon` | Course template completed by the team |
| Outcome | Reached the goal with less energy | Did not settle on an answer |

## Results

From the final report, December 2, 2018, for a 2.5 second motion solved with SQP:

| | Before | After | Change |
|---|---:|---:|---:|
| Total energy | 17.87 | 16.73 | 6.4% less |
| Energy lost to braking | 4.97 | 3.84 | 22.7% less |

The report labels these values in watts. They are energy, so the unit should be joules.

The GRG torques and speeds diverged with and without line search. The report names a better GRG setup, the battery and the gear ratio as future work.

## Run it

1. Open the folder in MATLAB with the Optimization Toolbox installed.
2. Run `callfun.m`. It starts from the stored torques, optimizes them and plots both sets.
3. To see the leg move, run `animation.m`. It also needs Peter Corke's Robotics Toolbox.

## Known gaps

- This README was written in December 2026 from the 2018 reports and code. The MATLAB files were not rerun for it.
- The code here is for an earlier 0.8 second motion. The files for the 2.5 second run in the results are not in the repository.
- `genRedGra.m` cannot run as it stands because `leg.m` is missing. Line search also needs `lineSearch.m`, which is missing too.
- The torque limits in `callfun.m` cover the first 4 of the 32 torques.
- The two methods use different leg sizes, so their numbers cannot be compared.

## Earlier work this project builds on

These are by other authors:

- N. Cahill, P. Wei, H. Yao, H. Bagheri and M. Naso, *Optimization of advanced mechanical leg structures*, a 2016 class project in the [course archive](https://principlesofoptimaldesign.org/project-archive/)
- N. Cahill, T. Sugar, M. Holgate and K. Schroeder, [*Understanding Power Loss due to Mechanical Antagonism and a New Power-Optimal Pseudoinverse for Redundant Actuators*](https://doi.org/10.1115/DETC2017-67942), ASME 2017

The course was taught by Max Yi Ren. The GRG template is by Max Yi Ren and Emrah Bayrak.

No license has been chosen for this repository. Please ask before reusing the code.
