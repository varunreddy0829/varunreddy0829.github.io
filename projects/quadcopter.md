---

title: Quadcopter Controls \& Autonomy

excerpt: LQR/MPC/SMC comparison + PX4/MAVROS Offboard with QGC supervision.

---



\*\*Stack:\*\* ROS 2 Humble, PX4-SITL, MAVROS, QGroundControl, Python/C++



\- Modeled dynamics and compared \*\*LQR, MPC, SMC\*\* (RMSE, settling, overshoot, effort) under wind/limits.

\- Bringing up \*\*PX4-SITL ↔ ROS 2 via MAVROS\*\*; verify heartbeat, arm, switch to \*\*OFFBOARD\*\*.

\- Implement \*\*Offboard\*\* position/velocity setpoints (≥20 Hz); supervise in \*\*QGroundControl\*\*.

\- State estimation \& filtering; log \*\*PX4 .ulg\*\* + \*\*rosbag2\*\*; validate \*\*takeoff → hover → figure-eight → land\*\*.

\- Containerize the workspace for reproducible runs.



\*\*Repo:\*\* <https://github.com/YOURUSERNAME/quadcopter-mavros>  

\*\*Demo:\*\* \*(embed video or image below)\*



!\[Quadcopter](/assets/quadcopter.jpg)



