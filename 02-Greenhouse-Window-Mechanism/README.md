# Greenhouse Temperature Regulation: Window-Opening Mechanism

**ME-4302 Mechanisms and Machines | Team project | July 2026**  
**Tools:** CAD, MATLAB, graphical and analytical mechanism analysis

> **Outcome:** Designed and analytically evaluated a single-input, one-degree-of-freedom four-bar linkage that achieves a modeled **35° window opening**. Iteration reduced calculated linkage torque by approximately **55%** while meeting the opening requirement. **A physical prototype has not yet been built.**

## Problem

A greenhouse needs ventilation to regulate temperature and humidity. I identified a need to open and close a roof window automatically, using a single rotary motor input. Future automation would respond to a temperature threshold.

The proposed mechanism needed to fit within the existing greenhouse frame and limited mounting locations, avoid binding, and achieve a **35° window opening** consistent with the roof geometry.

## My contribution

I identified the problem and **led the team's CAD design**, considering the linkage geometry, mounting constraints, and available space. The team performed the kinematic, load, gear, and force analyses described in the course report.

## Engineering approach

1. Selected a planar **four-bar linkage** to convert a single rotary input into controlled window rocking motion.
2. Modeled pin locations, link lengths, mounting interfaces, and overall geometry in CAD.
3. Examined linkage mobility and **Grashof's criterion**.
4. Used MATLAB vector-loop calculations for position, angular velocity, and endpoint motion over **100 analysis points**.
5. Compared graphical force methods, free-body diagrams, moment equilibrium, and MATLAB calculations.
6. Considered an ideal **60:1 planetary gear reduction** to adapt the input torque to an available motor.

The analysis modeled a **5 kg window load** and described an approximately **2.25 safety-factor allowance** for neglected effects. The ideal gearbox calculations did not include transmission efficiency losses.

## Design iterations

| Input and coupler link length | Calculated linkage torque | Ideal motor-side torque (60:1) | Predicted opening | Calculated input power |
| --- | ---: | ---: | ---: | ---: |
| Iteration 1: 20 cm | 47.6 N·m | 0.79 N·m | 35° | 11.85 W |
| Iteration 2: 10 cm | 10.2 N·m | 0.17 N·m | 23.7° | 2.55 W |
| Iteration 3: 15 cm | **21.6 N·m** | **0.36 N·m** | **35°** | **5.4 W** |

Iteration 2 minimized modeled torque, but **failed the window-opening requirement**. Iteration 3 preserved the required motion while reducing modeled linkage torque by approximately **55%** and input power by approximately **54%** relative to the first geometry.

After the course project, the team also examined finer link-length changes in MATLAB at approximately 1 mm increments. Those follow-up calculations are not presented as physical validation.

## Current status and next steps

The course-level CAD assembly and supporting mechanical analysis were completed. The linkage has **not** been fabricated or tested on the greenhouse, and the motor control, electronics, temperature sensing, and physical validation are still future work.

The next phase is to prototype the mechanism, measure real motor torque and opening motion, check interference, and compare the results against analytical predictions.

## Documentation

The team report contains detailed diagrams, calculations, MATLAB plots, and appendices. Selected figures can be added here after confirming permission. The original report contains student identifiers and is not published by default.

[Back to portfolio](../README.md)
