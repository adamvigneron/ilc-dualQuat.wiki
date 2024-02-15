# Key questions

- [ ] Why is the non-causal term dropped from the algorithm completely?
- [ ] Why does the paper claim that saturation is avoided when it is not?
- [ ] Can the conservative algorithm ever outperform the confident one?

# Paper 

"Iterative Learning Control of Spacecraft Proximity Operations Based on Confidence Level"   
Steve Ulrich and Kirk Hovell  
AIAA GNC 2017  
[https://arc.aiaa.org/doi/10.2514/6.2017-1046](https://arc.aiaa.org/doi/10.2514/6.2017-1046)

# Introduction

The main **contribution** is learning-based control for fast and precise trajectory tracking for small free-flyer robotic spacecraft proximity operations.  

The method is **safe** because it transitions from conservative to confident learning.

The method is **efficient** because it presents a minimal computational load.

The **key capability** is the tracking of the desired relative motion (accurate and precise) despite perturbations and dynamic uncertainties, complicated by the short timescale and small separations at play.

# Background

- Reference missions
    - DEOS
    - DARPA Phoenix
    - DARPA RSGS
    - ESA CleanSpace
    - NASA Restore-L
- Terminology
    - on-orbit servicing 
    - orbital debris removal (e.g., depleted rocket engines, decommissioned communication satellites)
    - proximity operations (rendezvous, inspect, and capture an uncooperative and possibly tumbling target)
- Key words
    - autonomy
    - robotic spacecraft
    - dexterous robotic arms
    - uncooperative target

## Literature review
- clohessy-wiltshire equations
    - see clohessy1960
- double-integrator dominates
    - see fehse2003, §6.2.3
- linear feedback appropriate
    - regulation problem
    - tracking a prescribed trajectory
    - PID, phase-plane, LQR, MPC (refs)
- nonlinear control
    - improve trajectory tracking
    - adaptive feedback linearization
    - sliding mode control
    - state-dep. Ricatti equation
    - direct adaptive control
- granite slabs!
    - POSEIDYN naval postgraduate
    - TEAMS dlr
- learning
    - see arimoto1984
    - model-based ILC
    - indirect adaptive ILC
    - robust periodic learning control
    - disturbance reject / compensate

> [!TIP]
> The second paragraph of Page 2 is a great reference for the inspection orbit problem.

## Contributions 
1. confidence level factor
    - causal feedback + non-causal learning
    - real-time implementation
    - transition from conservative to confident
    - avoids actuator saturation on early iterations
    - no need for online predictors of state / dist.
2. experimental results

# Analysis

Paper simulation results reproduced in a [MATLAB script](../blob/main/literature/ulrich2017.mlx).

## Actuator saturation

I was a bit surprised to see that saturation occurs for both the confident and conservative approach.

To understand why, note that we are starting at rest (i.e., $v = 0$) yet our desired trajectory starts at

$$ v = \omega r = \frac{ 2 \pi r }{ T } = \frac{ 2 \pi \thinspace 50 \thinspace \mathrm{m} } { 300 \thinspace \mathrm{s} } = 1.04 \thinspace \mathrm{m \cdot s^{-1} } $$

which combines with the corresponding derivative gain $[k_d]_{33} = 3$ to saturate our 2.5 N thruster, *regardless* of the learning approach.

Note that the calculated $\Delta v$ corresponds to a thruster pulse of length

$$ \Delta t = \frac{ m \Delta v }{ F } = \frac{ 20 \thinspace \mathrm{kg} \cdot 1.04 \thinspace \mathrm{m \cdot s^{-1} } }{ 2.5 \thinspace \mathrm{N} } = 8.4 \thinspace \mathrm{s}. $$

This is approximately the pulse length to which both approaches converge.

## Confident vs. conservative

Running 10 iterations confident AFTER 10 iterations conservative doesn't seem to help, at least using the 3D average metric -- possibly it helps with a different metric.

Running 20 iterations conservative also doesn't seem improve that metric.

## Updated reference trajectory

Note that the desired inspection trajectory requires a centripetal force of

$$ F_c = m a_c = m \omega^2 r = m \left( \frac{ 2 \pi }{ T } \right)^2 r = 20 \thinspace \mathrm{kg} \cdot \left( \frac{ 2 \pi }{ 300 \thinspace \mathrm{s} } \right)^2 \cdot 50 \thinspace \mathrm{m} = 0.44 \thinspace \mathrm{N}. $$

We could, for example, design a reference trajectory which apportions
- ~0.5 N to the centripetal acceleration, and
- ~1.0 N to for the along-track thruster pulse.

Such an approach is also included in the [MATLAB script](../blob/main/literature/ulrich2017.mlx).