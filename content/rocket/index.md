---
menus: "main" # don't change
title: "TVC Rocket"
date: "2026-10-20"
summary: "This is a finless model rocket that keeps itself upright by steering its own motor.  The body is a 20 oz Red Bull can with a 3D-printed nose cone, and since it has no fins, the only thing keeping it pointed up is a gimbaled motor mount driven by two servos.<br><br>I designed the gimbal, motor mount, nose, and battery sled in OpenSCAD.  An ESP32 reads an MPU-6050, estimates attitude with a complementary filter, and runs a PD loop that tilts the motor up to about 7 degrees in pitch and yaw.  The parachute is released by a servo latch a set time after burnout.<br><br>To find out whether the design could fly before printing anything, I built a 3DOF flight simulator in Go that models the servos, including their lag, backlash, and deadband.  Each design change is run through hundreds of simulated flights with random wind gusts, and it only goes in if at least 99% of them pass.  The servos, linkage geometry, and mass layout were all picked that way.<br><br>It has not flown yet.  I am still iterating on the mass layout and motor in simulation, and after that comes printing and bench testing: weighing every part, balancing for center of gravity, measuring servo travel and free play, and a drop test before any motor is lit.<br><br>Stack highlights: OpenSCAD, Go, ESP32, MPU-6050, 3D-printed PETG."
backgroundColor: "#101010"
accentColor: "#FFFFFF"
---
{{< figure src="hero.png" title="Full vehicle" width="3840" >}}
{{< figure src="aft.png" title="Gimbal below the can" width="1600" >}}
{{< figure src="gimbal.png" title="Gimbal deflected 8 degrees in pitch" width="1600" >}}
