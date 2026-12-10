
---
layout: project
title: Pitch Perfect
published: True
description: Modeling an aircraft's pitch dynamics and using feedback control to hold a commanded pitch angle and reject disturbances
technologies: MATLAB, Simulink
image:
---

# Pitch Perfect: Keeping an Aircraft in Control

**MAE 3260 System Dynamics final group project**

**My contribution:** I wrote the disturbance rejection analysis (the last section below) and checked the feedback control and steady state results against the model.

## Abstract

For this project we explored an aircraft's pitch dynamics and investigated how its response changes under different control strategies. Using a simplified linear model of aircraft pitch motion, we studied the open loop behavior, developed a transfer function, analyzed the response to different inputs, and explored how feedback control improves performance. The project shows how mathematical models and control systems can predict and regulate aircraft motion.

**MAE 3260 concepts and skills applied:** ODEs, transfer functions, state space, stability, step response, feedback control.

## System Modeling

The dynamic variables are small perturbations from a steady, trimmed flight condition.

| Variable | Description | Units |
| --- | --- | --- |
| θ | Aircraft pitch angle | rad |
| δe | Elevator deflection angle (the control surface on the tail) | rad |
| q | Pitch angular velocity | rad/s |
| α | Angle of attack | rad |
| Iyy | Mass moment of inertia about the pitch axis | kg m² |
| M | Net pitching moment about the center of gravity | N m |

**Input:** elevator deflection δe(t). **Output:** pitch angle θ(t).

**Modeling assumptions**

* The aircraft is a rigid body.
* Only longitudinal motion is considered. Roll and yaw are neglected.
* The aircraft operates near a steady, trimmed flight condition, and small perturbations allow linearization.
* Mass and moment of inertia are constant, and forward airspeed is approximately constant.
* Elevator actuator dynamics are neglected.
* The flight path angle stays approximately constant during small perturbations, so the angle of attack perturbation equals the pitch angle perturbation (α ≈ θ).

**Governing equations**

Newton's second law for rotation, with q = θ', gives Iyy q' = M, and the linearized pitching moment is M = Mα α + Mq q + Mδ δe. Using α ≈ θ:

```
θ' = q
q' = (Mα/Iyy) θ + (Mq/Iyy) q + (Mδ/Iyy) δe
```

with state vector x = [θ; q], input δe and output θ. In state space form x' = Ax + Bu, y = Cx + Du:

```
A = [ 0        1      ]    B = [ 0      ]    C = [1 0]    D = 0
    [ Mα/Iyy   Mq/Iyy ]        [ Mδ/Iyy ]
```

D is zero because the elevator does not change the pitch angle instantly. The derivatives Mα, Mq and Mδ are the pitching moment per unit angle of attack, pitch rate and elevator deflection.

## Open Loop Analysis

Taking the Laplace transform with zero initial conditions gives the open loop transfer function:

```
F(s) = Θ(s) / Δe(s) = (Mδ/Iyy) / ( s² − (Mq/Iyy) s − (Mα/Iyy) )
```

This is a second order system with

```
natural frequency   ωn = sqrt( −Mα / Iyy )
damping ratio       ζ  = −Mq / ( 2 sqrt( −Iyy Mα ) )
DC gain             F(0) = −Mδ / Mα
```

**Signs for a conventional, statically stable aircraft:** Iyy > 0, Mα < 0 (a nose up disturbance produces a restoring nose down moment), Mq < 0 (pitch rate is damped), and Mδ < 0 (positive δe, trailing edge down, pushes the nose down). So F(0) is negative.

**Stability.** The poles are the roots of s² − (Mq/Iyy) s − (Mα/Iyy). Both coefficients are positive, so both poles are in the left half plane and the aircraft is asymptotically stable.

**Step response.** For a step input δe,0 in the underdamped case (0 < ζ < 1), the pitch angle oscillates and settles:

```
θ(t) = F(0) δe,0 [ 1 − (1/sqrt(1 − ζ²)) e^(−ζ ωn t) sin(ωd t + arccos ζ) ],   ωd = ωn sqrt(1 − ζ²)
```

At low frequency the frequency response is flat at the DC gain, and it peaks near ωn when the damping is low.

**Transient response (underdamped)**

* Rise time: tr ≈ 1.8 / ωn. A larger |Mα| or a smaller Iyy gives a faster response.
* Settling time: ts ≈ 5 / (ζ ωn) = −10 Iyy / Mq. It depends on pitch damping and inertia, not on Mα.
* Overshoot: Mp = exp( −ζπ / sqrt(1 − ζ²) ). More pitch damping reduces overshoot, and a larger |Mα| without more damping increases it.

**Steady state.** For a step δe,0, the final value is θss = F(0) δe,0 = (−Mδ/Mα) δe,0. The step input produces a finite steady state pitch angle, so the aircraft can hold an angle without feedback.

## Feedback Control

For control it is convenient to make positive input pitch the nose up. We define u = −δe, so the transfer function becomes

```
P(s) = Θ(s) / U(s) = b / ( s² + a1 s + a0 ),    b = −Mδ/Iyy,   a1 = −Mq/Iyy,   a0 = −Mα/Iyy
```

and b, a1 and a0 are all positive. The DC gain is P(0) = b/a0 = Mδ/Mα.

A PD controller uses the pitch angle error and the measured pitch rate (from a rate gyro) so the aircraft goes to a commanded angle θref:

```
error:        e = θref − θ
control law:  u = Kp (θref − θ) − Kd θ'
```

Substituting this into the model gives the closed loop transfer function

```
Θ(s) / Θref(s) = b Kp / ( s² + (a1 + b Kd) s + (a0 + b Kp) )
```

The denominator is the characteristic polynomial and its roots are the closed loop poles. Kp raises the stiffness (a0 becomes a0 + b Kp) and Kd raises the damping (a1 becomes a1 + b Kd).

**Steady state error.** This aircraft model has no integrator, so at s = 0 the closed loop gain is b Kp / (a0 + b Kp), which is less than 1. The aircraft settles near the commanded angle but not exactly at it, with a steady state error of θref · a0 / (a0 + b Kp). A larger Kp reduces the error but does not remove it.

**Proportional control (Kd = 0).** The closed loop natural frequency is sqrt(a0 + b Kp) and the damping ratio is a1 / ( 2 sqrt(a0 + b Kp) ). Raising Kp makes the response faster and reduces the steady state error, but it lowers the damping and increases overshoot.

**PD control.** With Kd the damping ratio becomes (a1 + b Kd) / ( 2 sqrt(a0 + b Kp) ). Kd restores damping without changing the steady state error, so the response settles faster with less oscillation.

## Disturbance Rejection

To test disturbance rejection, we add an unwanted constant control input d = 0.02 rad (about 1.1 degrees) on top of what the controller commands, with the reference held at zero, and ask how far the pitch angle moves. This stands in for a trim error or a steady gust load that tilts the nose. The disturbance enters after the controller, at the input of the aircraft.

Without feedback, a step disturbance settles to P(0) d = b d / a0, which is set only by the aircraft's own pitch stiffness. With the PD controller, we find the steady state by setting the derivatives to zero in the closed loop equation

```
θ'' + (a1 + b Kd) θ' + (a0 + b Kp) θ = b d
```

which gives

```
θss = b d / ( a0 + b Kp )
```

Feedback divides the offset by 1 + b Kp / a0, so a larger Kp gives a smaller offset. Kd does not change it, because the derivative term is zero at steady state, but it adds damping so the response settles with less oscillation. A PD controller can reduce the offset but never remove it. Only an integral term would.

### Results

We simulated the disturbance for three controllers (Kp = 2, Kd = 0; Kp = 5, Kd = 0; Kp = 5, Kd = 1) in MATLAB, using the values of b, a1 and a0 from the model. Figure 5 shows the pitch angle over time, and the table compares the simulated final offsets with the formula above.

**Figure 5.** Pitch angle response to a 0.02 rad step disturbance, open loop and closed loop. *(add the MATLAB plot here)*

| Controller | Predicted offset (rad) | Simulated final offset (rad) | Peak (rad) |
| --- | --- | --- | --- |
| Open loop (b d / a0) |  |  |  |
| Kp = 2, Kd = 0 |  |  |  |
| Kp = 5, Kd = 0 |  |  |  |
| Kp = 5, Kd = 1 |  |  |  |

The simulated offsets should match the formula, which checks the derivation. Raising Kp shrinks the offset, and adding Kd leaves the offset unchanged but lowers the peak. Feedback keeps the aircraft near the commanded pitch angle but does not remove the offset completely, so an integral term is the natural next step.

```matlab
% b, a1, a0 from the model
P = tf(b, [1 a1 a0]);
d = 0.02; t = 0:0.005:10;
gains = [2 0; 5 0; 5 1];
figure; hold on; grid on
plot(t, d*step(P,t), 'k--', 'LineWidth', 1.5)
names = {'Open loop'};
fprintf('Open loop: predicted final %.4f rad\n', dcgain(P)*d)
for i = 1:size(gains,1)
    Kp = gains(i,1); Kd = gains(i,2);
    C  = pid(Kp, 0, Kd, 0.01);
    Pd = feedback(P, C);
    y  = d*step(Pd,t);
    plot(t, y, 'LineWidth', 1.5)
    names{end+1} = sprintf('Kp=%g, Kd=%g', Kp, Kd);
    pred = dcgain(P)*d/(1 + dcgain(P)*Kp);
    fprintf('Kp=%g Kd=%g: predicted %.4f, final %.4f, peak %.4f rad\n', Kp, Kd, pred, y(end), max(y))
end
legend(names)
xlabel('Time (s)'); ylabel('Pitch angle \theta (rad)')
```

## References

* Cornell MAE 5070, Aircraft Dynamic Stability notes: https://courses.cit.cornell.edu/mae5070/DynamicStability.pdf
