---
menus: "main" # don't change
title: "TVC Rocket"
date: "2026-11-15"
summary: "This is a guided model rocket built inside a 20 oz aluminum drink can.  A two-axis gimbal steers the motor for pitch and yaw, four fins on a single servo control roll, and a servo-released flip-top nose deploys the parachute.<br><br>It is 351 mm tall and 66 mm across, with a predicted liftoff mass of 413 g on an Estes E12 motor.  Two MG90S servos tilt the motor through a 7 degree cone using ball-stud pushrods, and because the linkage is non-linear, the firmware drives it from an inverse-kinematics table.  A third servo turns a roll ring that moves all four fins together.  A fourth holds the nose latch, which is loaded so that it cannot back-drive the servo whether it is powered or not.  The nose is opened by a spring instead of pyrotechnics, so the whole rocket is reusable.<br><br>The flight computer is an ESP32 with an MPU6050 and a BME280 barometer, running C on FreeRTOS and polling the IMU at 1 kHz.  It releases the parachute at barometric apogee with a 6 second timer as a backup, and deploys early if the rocket tilts past a limit after burnout.  A custom flight computer board is planned as a lighter second version.<br><br>The first flight is planned before 2027.  In simulation, the lighter version reaches about 137 m (450 ft) at a top speed near 93 mph.<br><br>Stack highlights: ESP32, C, FreeRTOS, MPU6050, BME280, MG90S servos, 3D-printed PLA."
backgroundColor: "#101010"
accentColor: "#FFFFFF"
---
{{< figure src="hero.jpg" title="Render: full vehicle" width="1440" >}}
{{< figure src="xray.jpg" title="Render: internal layout" width="1440" >}}
{{< figure src="gimbal.jpg" title="Render: gimbal, servos, and pushrods with the motor deflected" width="2560" >}}
{{< figure src="flight-computer.jpg" title="Render: flight computer bay" width="2560" >}}
{{< figure src="recovery-latch.jpg" title="Render: parachute, nose latch, and deploy servo" width="2560" >}}
