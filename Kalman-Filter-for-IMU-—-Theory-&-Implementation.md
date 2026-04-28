<head></head><h1 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Kalman Filter for IMU — Theory &amp; Implementation</h1><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Table of Contents</h2><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><a href="https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#overview">Overview</a></li><li><a href="https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#why-use-a-kalman-filter-for-imu">Why Use a Kalman Filter for IMU?</a></li><li><a href="https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#system-model">System Model</a></li><li><a href="https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#the-two-step-algorithm">The Two-Step Algorithm</a><ul><li><a href="https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#step-1-prediction-time-update">Step 1: Prediction (Time Update)</a></li><li><a href="https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#step-2-correction-measurement-update">Step 2: Correction (Measurement Update)</a></li></ul></li><li><a href="https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#key-matrices-and-what-they-mean">Key Matrices and What They Mean</a></li><li><a href="https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#how-to-tune-the-filter">How to Tune the Filter</a></li><li><a href="https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#limitations-and-extensions">Limitations and Extensions</a></li><li><a href="https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#references--open-source-resources">References &amp; Open-Source Resources</a></li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Overview</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">A<span class="Apple-converted-space"> </span><strong>Kalman Filter (KF)</strong><span class="Apple-converted-space"> </span>is an optimal recursive state estimator for linear systems with Gaussian noise. In the context of an IMU, it fuses noisy sensor measurements (accelerometer, gyroscope) with a motion model to produce a cleaner, lower-latency estimate of the robot's state (e.g., position, velocity, orientation).</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">This page covers the discrete-time linear KF — the foundation before extending to EKF or UKF for full 3D navigation.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Why Use a Kalman Filter for IMU?</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Raw IMU data has two fundamental problems:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Gyroscope drift</strong><span class="Apple-converted-space"> </span>— integrating angular velocity accumulates error over time.</li><li><strong>Accelerometer noise</strong><span class="Apple-converted-space"> </span>— high-frequency vibrations cause noisy instantaneous readings.</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The Kalman Filter solves this by maintaining a<span class="Apple-converted-space"> </span><em>probabilistic estimate</em><span class="Apple-converted-space"> </span>of the state. Instead of trusting the sensor blindly, it weighs the model prediction against the incoming measurement based on their relative uncertainties — automatically, at every time step.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">System Model</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The discrete-time linear KF assumes the following generative model:</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>State transition (process model):</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>x_{k+1} = A * x_k + B * u_k + w_k
</code></pre><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Observation model:</strong></p><pre style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><code>z_k = H * x_k + v_k
</code></pre>
Symbol | Meaning
-- | --
x_k | State vector at time step k (e.g., [position, velocity])
u_k | Control input (e.g., IMU acceleration reading)
z_k | Measurement vector (e.g., position from another sensor)
A | State transition matrix — how the state evolves without input
B | Control matrix — maps control input to state
H | Observation matrix — maps state space to measurement space
w_k | Process noise: w_k ~ N(0, Q)
v_k | Measurement noise: v_k ~ N(0, R)
Q | Process noise covariance
R | Measurement noise covariance

<p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Practical workflow:</strong></p><ol style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li>Set<span class="Apple-converted-space"> </span><code>R</code><span class="Apple-converted-space"> </span>from the sensor datasheet noise variance.</li><li>Set<span class="Apple-converted-space"> </span><code>Q</code><span class="Apple-converted-space"> </span>very small (e.g.,<span class="Apple-converted-space"> </span><code>1e-4 * I</code>).</li><li>Run the filter and visualize estimated vs. ground truth (use<span class="Apple-converted-space"> </span><code>rosbag2</code><span class="Apple-converted-space"> </span>+<span class="Apple-converted-space"> </span><code>PlotJuggler</code><span class="Apple-converted-space"> </span>or<span class="Apple-converted-space"> </span><code>rqt_plot</code>).</li><li>Increase<span class="Apple-converted-space"> </span><code>Q</code><span class="Apple-converted-space"> </span>gradually until the estimate tracks fast motion without being noisy.</li></ol><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">Limitations and Extensions</h2><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">The linear KF has important limitations for real IMU applications:</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Linearity assumption</strong><span class="Apple-converted-space"> </span>— Real IMU integration (especially 3D rotation via quaternions) is nonlinear. For full orientation estimation you need one of:</p><ul style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><li><strong>Extended Kalman Filter (EKF)</strong><span class="Apple-converted-space"> </span>— linearizes nonlinear models via Jacobians at each step.</li><li><strong>Unscented Kalman Filter (UKF)</strong><span class="Apple-converted-space"> </span>— propagates sigma points through the nonlinear function; more accurate than EKF for highly nonlinear systems.</li><li><strong>Error-State Kalman Filter (ESKF)</strong><span class="Apple-converted-space"> </span>— the standard for high-accuracy IMU preintegration (used in PX4, MSCKF, etc.).</li></ul><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>No bias estimation</strong><span class="Apple-converted-space"> </span>— IMUs have slowly drifting biases on gyro and accel axes. A proper IMU filter augments the state vector with bias terms.</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Gaussian assumption</strong><span class="Apple-converted-space"> </span>— Outlier measurements (hard bumps, vibrations) are not handled gracefully. Consider outlier rejection or a robust filter variant if needed.</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h2 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">References &amp; Open-Source Resources</h2><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">📖 Textbook / Interactive Book</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>Kalman and Bayesian Filters in Python</strong><span class="Apple-converted-space"> </span>— Roger R. Labbe<br>The best free, practical introduction available. Covers linear KF → EKF → UKF step by step with interactive Jupyter notebooks and solved exercises.<br>→ https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🔧 Python Library</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>FilterPy</strong><span class="Apple-converted-space"> </span>— Roger R. Labbe (MIT License)<br>Clean, well-documented Python library that implements KF, EKF, UKF, particle filters, smoothers, and more. Companion to the book above. Code is intentionally written to match the math equations 1:1, making it excellent for learning.<br>→ https://github.com/rlabbe/filterpy<br>→ Docs: https://filterpy.readthedocs.io</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">🤖 ROS 2 Implementations</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>robot_localization</strong><span class="Apple-converted-space"> </span>(the standard ROS 2 EKF/UKF package)<br>The most widely used sensor fusion package in ROS 2. Fuses IMU, odometry, and GPS via EKF or UKF. Highly configurable via YAML. This is the production-ready choice if you need a drop-in solution.<br>→ https://github.com/cra-ros-pkg/robot_localization</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>kalman_filter_localization</strong><span class="Apple-converted-space"> </span>— rsasaki0109<br>A clean ROS 2 package implementing KF-based 3D localization fusing GNSS / IMU / Odometry. Useful reference for how to wire a Kalman filter into ROS 2 subscriber/publisher nodes.<br>→ https://github.com/rsasaki0109/kalman_filter_localization</p><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>kinematic_arbiter</strong><span class="Apple-converted-space"> </span>— riscmaster<br>ROS 2 EKF sensor fusion package with a "mediated" filter that uses chi-square tests to detect and handle bad measurements. Includes a well-documented single-DOF Python demo — good for understanding the filter step by step before integrating into a full system.<br>→ https://github.com/riscmaster/kinematic_arbiter</p><hr style="font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><h3 style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;">📄 Advanced: Error-State KF for IMU Preintegration</h3><p style="caret-color: rgb(0, 0, 0); color: rgb(0, 0, 0); font-style: normal; font-variant-caps: normal; font-weight: 400; letter-spacing: normal; orphans: auto; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: auto; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration: none;"><strong>ESKF</strong><span class="Apple-converted-space"> </span>— EliaTarasov<br>ROS Error-State Kalman Filter based on PX4/ecl. Fuses GPS, magnetometer, vision pose, optical flow, and range finder with IMU. Relevant if the project moves toward full multi-sensor fusion beyond RTABMap.<br>→ https://github.com/EliaTarasov/ESKF</p># Kalman Filter for IMU — Theory & Implementation

## Table of Contents

1. [[Overview](https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#overview)](#overview)
2. [[Why Use a Kalman Filter for IMU?](https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#why-use-a-kalman-filter-for-imu)](#why-use-a-kalman-filter-for-imu)
3. [[System Model](https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#system-model)](#system-model)
4. [[The Two-Step Algorithm](https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#the-two-step-algorithm)](#the-two-step-algorithm)
   - [[Step 1: Prediction (Time Update)](https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#step-1-prediction-time-update)](#step-1-prediction-time-update)
   - [[Step 2: Correction (Measurement Update)](https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#step-2-correction-measurement-update)](#step-2-correction-measurement-update)
5. [[Key Matrices and What They Mean](https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#key-matrices-and-what-they-mean)](#key-matrices-and-what-they-mean)
6. [[How to Tune the Filter](https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#how-to-tune-the-filter)](#how-to-tune-the-filter)
7. [[Limitations and Extensions](https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#limitations-and-extensions)](#limitations-and-extensions)
8. [[References & Open-Source Resources](https://claude.ai/chat/dc8dead8-50ce-49ee-9f33-b0d73e79f098#references--open-source-resources)](#references--open-source-resources)

---

## Overview

A **Kalman Filter (KF)** is an optimal recursive state estimator for linear systems with Gaussian noise. In the context of an IMU, it fuses noisy sensor measurements (accelerometer, gyroscope) with a motion model to produce a cleaner, lower-latency estimate of the robot's state (e.g., position, velocity, orientation).

This page covers the discrete-time linear KF — the foundation before extending to EKF or UKF for full 3D navigation.

---

## Why Use a Kalman Filter for IMU?

Raw IMU data has two fundamental problems:

- **Gyroscope drift** — integrating angular velocity accumulates error over time.
- **Accelerometer noise** — high-frequency vibrations cause noisy instantaneous readings.

The Kalman Filter solves this by maintaining a *probabilistic estimate* of the state. Instead of trusting the sensor blindly, it weighs the model prediction against the incoming measurement based on their relative uncertainties — automatically, at every time step.

---

## System Model

The discrete-time linear KF assumes the following generative model:

**State transition (process model):**
```
x_{k+1} = A * x_k + B * u_k + w_k
```

**Observation model:**
```
z_k = H * x_k + v_k
```

| Symbol | Meaning |
|--------|---------|
| `x_k` | State vector at time step k (e.g., `[position, velocity]`) |
| `u_k` | Control input (e.g., IMU acceleration reading) |
| `z_k` | Measurement vector (e.g., position from another sensor) |
| `A` | State transition matrix — how the state evolves without input |
| `B` | Control matrix — maps control input to state |
| `H` | Observation matrix — maps state space to measurement space |
| `w_k` | Process noise: `w_k ~ N(0, Q)` |
| `v_k` | Measurement noise: `v_k ~ N(0, R)` |
| `Q` | Process noise covariance |
| `R` | Measurement noise covariance |

**Key assumption:** `w_k` and `v_k` are independent, zero-mean Gaussian random variables.

---

## The Two-Step Algorithm

The KF alternates between two steps every time step:

```
┌──────────────────────────────────────────────────────┐
│                  KALMAN FILTER LOOP                  │
│                                                      │
│  ┌──────────────┐          ┌──────────────────────┐  │
│  │  PREDICTION  │ ──────►  │     CORRECTION       │  │
│  │ (Time Update)│          │ (Measurement Update) │  │
│  └──────────────┘          └──────────────────────┘  │
│        ▲                              │               │
│        └──────────────────────────────┘               │
└──────────────────────────────────────────────────────┘
```

### Step 1: Prediction (Time Update)

Project the current estimate forward using the process model:

**State prediction:**
```
x̂_{k+1}⁻ = A * x̂_k + B * u_k
```

**Covariance prediction:**
```
P_{k+1}⁻ = A * P_k * Aᵀ + Q
```

**Intuition:** `P` is our uncertainty about the state. Propagating through `A` spreads that uncertainty, and adding `Q` accounts for additional noise from the process itself (unmodeled forces, wheel slip, etc.).

**Derivation:**

Define the prior error `e_k⁻ = x_k - x̂_k⁻`. Substituting the process model:
```
e_{k+1}⁻ = A * e_k⁻ + w_k
```
Taking the expectation of the outer product gives the covariance prediction equation above.

---

### Step 2: Correction (Measurement Update)

When a new sensor measurement `z_k` arrives, update the estimate:

**Innovation (residual):**
```
y_k = z_k - H * x̂_k⁻
```

**Innovation covariance:**
```
S_k = H * P_k⁻ * Hᵀ + R
```

**Kalman Gain:**
```
K_k = P_k⁻ * Hᵀ * S_k⁻¹
```

**State update:**
```
x̂_k⁺ = x̂_k⁻ + K_k * y_k
```

**Covariance update (Joseph form — numerically stable):**
```
P_k⁺ = (I - K_k*H) * P_k⁻ * (I - K_k*H)ᵀ + K_k * R * K_kᵀ
```

**Intuition for the Kalman Gain:**

`K` automatically balances trust between the model and the sensor:
- If `R` is large (noisy sensor) → `K` is small → rely more on the model prediction.
- If `Q` is large (uncertain model) → `K` is large → rely more on the measurement.

**Derivation of optimal K (orthogonality principle):**

The optimal `K` minimizes the trace of the posterior covariance. Equivalently, it requires the posterior error to be uncorrelated with the innovation:
```
E[e_k⁺ * y_kᵀ] = 0
→ P_k⁻ * Hᵀ = K_k * S_k
→ K_k = P_k⁻ * Hᵀ * S_k⁻¹
```

> **Numerical tip:** Computing `K` via explicit matrix inversion (`inv(S)`) is numerically unstable for near-singular `S`. A more stable approach is to solve the linear system `Sᵀ * Kᵀ = (P * Hᵀ)ᵀ` using a dedicated solver (e.g., `numpy.linalg.solve`), then transpose the result.

---

## Key Matrices and What They Mean

### `Q` — Process Noise Covariance

Represents how much you trust your **motion model**. Larger `Q` → model is expected to drift more → filter reacts faster to new measurements.

Diagonal entries correspond to variance per state dimension. Start with values from physical intuition (e.g., expected acceleration variance for a velocity state).

### `R` — Measurement Noise Covariance

Represents how much you trust your **sensor**. Larger `R` → noisier measurements → filter relies more on the prediction. Initialize from the sensor's datasheet noise specification.

### `P` — Error Covariance

The filter's internal estimate of its own uncertainty. It shrinks when informative measurements arrive and grows during the prediction step. Initialize with a large diagonal to indicate high uncertainty at startup.

### Quick reference:

| Matrix | Rule of thumb |
|--------|--------------|
| `Q` | Small initially; increase if estimate lags fast dynamics |
| `R` | Set to sensor datasheet variance; increase if estimate is jumpy |
| `P0` | Large diagonal (e.g., `100 * I`) to indicate uncertainty at t=0 |
| `x0` | Best guess of initial state (often zero or last known value) |

---

## How to Tune the Filter

| Symptom | Likely Cause | Fix |
|---------|-------------|-----|
| Estimate lags behind truth | `R` too large — over-trusting model | Decrease `R` |
| Estimate is jumpy / noisy | `R` too small — over-trusting sensor | Increase `R` |
| Estimate diverges slowly | `Q` too small | Increase `Q` |
| Estimate ignores abrupt dynamics | `Q` too large | Decrease `Q` |
| Filter is slow to initialize | `P0` too small | Increase `P0` diagonal |

**Practical workflow:**
1. Set `R` from the sensor datasheet noise variance.
2. Set `Q` very small (e.g., `1e-4 * I`).
3. Run the filter and visualize estimated vs. ground truth (use `rosbag2` + `PlotJuggler` or `rqt_plot`).
4. Increase `Q` gradually until the estimate tracks fast motion without being noisy.

---

## Limitations and Extensions

The linear KF has important limitations for real IMU applications:

**Linearity assumption** — Real IMU integration (especially 3D rotation via quaternions) is nonlinear. For full orientation estimation you need one of:
- **Extended Kalman Filter (EKF)** — linearizes nonlinear models via Jacobians at each step.
- **Unscented Kalman Filter (UKF)** — propagates sigma points through the nonlinear function; more accurate than EKF for highly nonlinear systems.
- **Error-State Kalman Filter (ESKF)** — the standard for high-accuracy IMU preintegration (used in PX4, MSCKF, etc.).

**No bias estimation** — IMUs have slowly drifting biases on gyro and accel axes. A proper IMU filter augments the state vector with bias terms.

**Gaussian assumption** — Outlier measurements (hard bumps, vibrations) are not handled gracefully. Consider outlier rejection or a robust filter variant if needed.

---

## References & Open-Source Resources

### 📖 Textbook / Interactive Book

**Kalman and Bayesian Filters in Python** — Roger R. Labbe  
The best free, practical introduction available. Covers linear KF → EKF → UKF step by step with interactive Jupyter notebooks and solved exercises.  
→ https://github.com/rlabbe/Kalman-and-Bayesian-Filters-in-Python

---

### 🔧 Python Library

**FilterPy** — Roger R. Labbe (MIT License)  
Clean, well-documented Python library that implements KF, EKF, UKF, particle filters, smoothers, and more. Companion to the book above. Code is intentionally written to match the math equations 1:1, making it excellent for learning.  
→ https://github.com/rlabbe/filterpy  
→ Docs: https://filterpy.readthedocs.io

---

### 🤖 ROS 2 Implementations

**robot_localization** (the standard ROS 2 EKF/UKF package)  
The most widely used sensor fusion package in ROS 2. Fuses IMU, odometry, and GPS via EKF or UKF. Highly configurable via YAML. This is the production-ready choice if you need a drop-in solution.  
→ https://github.com/cra-ros-pkg/robot_localization

**kalman_filter_localization** — rsasaki0109  
A clean ROS 2 package implementing KF-based 3D localization fusing GNSS / IMU / Odometry. Useful reference for how to wire a Kalman filter into ROS 2 subscriber/publisher nodes.  
→ https://github.com/rsasaki0109/kalman_filter_localization

**kinematic_arbiter** — riscmaster  
ROS 2 EKF sensor fusion package with a "mediated" filter that uses chi-square tests to detect and handle bad measurements. Includes a well-documented single-DOF Python demo — good for understanding the filter step by step before integrating into a full system.  
→ https://github.com/riscmaster/kinematic_arbiter

---

### 📄 Advanced: Error-State KF for IMU Preintegration

**ESKF** — EliaTarasov  
ROS Error-State Kalman Filter based on PX4/ecl. Fuses GPS, magnetometer, vision pose, optical flow, and range finder with IMU. Relevant if the project moves toward full multi-sensor fusion beyond RTABMap.  
→ https://github.com/EliaTarasov/ESKF