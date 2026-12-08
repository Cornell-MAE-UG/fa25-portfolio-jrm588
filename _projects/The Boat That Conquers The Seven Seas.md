---
layout: project
title: Autonomous Boat Dynamics and Control
description: Modeling and closed-loop heading control of an autonomous boat
technologies: MATLAB, Simulink, Control Systems
pdf: assets/AutoBoat-Final-Report.pdf
image: assets/images/autoboat.jpeg
---

This project explores the dynamics and control of an autonomous boat based on Cornell AutoBoat's 2026 vessel, Scooby. Our team developed a mathematical model of the boat's yaw dynamics, estimated its physical parameters, analyzed its dynamic response, and designed a heading controller using MATLAB.

## My Contribution

My individual contribution focused on designing and optimizing a closed-loop proportional-derivative (PD) controller to regulate the boat's heading. I evaluated the controller's performance based on rise time, settling time, overshoot, steady-state error, actuator torque, and disturbance rejection.

Using MATLAB simulations, I analyzed the initial controller response and adjusted the proportional and derivative gains to improve transient performance and disturbance attenuation. The controller was designed to maintain accurate heading control while minimizing the effects of external disturbances such as waves.

**Skills demonstrated:** Control system design, PD controllers, MATLAB simulations, transfer functions, transient response analysis, controller tuning, and disturbance rejection.

## Team

- **Adam Zakhir:** Parameter estimation (rotational inertia and damping)
- **Anthony Wang:** ODE and transfer function modeling
- **Jawad Mohamed:** Closed-loop PD heading controller
- **Mehrab Hossain:** Step and frequency response analysis

[View Our Report]({{ "assets/AutoBoat-Final-Report.pdf" | relative_url }})
