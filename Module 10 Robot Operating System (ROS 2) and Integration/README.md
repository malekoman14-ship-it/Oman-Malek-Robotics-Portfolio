# Module 10 · Robot Operating System (ROS 2) and Integration

**Oman Malek · ITAI 2374**

## Lab 10 · SunFounder Controller integration

I paired the Raspberry Pi Dog with the SunFounder Controller app, sent movement commands, and recorded how the robot responded. Comparing the requested and observed movements helped me see why coordination, calibration, and repeated testing matter when software controls hardware.

[Read the Lab 09 and 10 report](Lab_09_and_10_Report.pdf)

## Connection to ROS 2 integration

The lab used the SunFounder Controller app to demonstrate the path from a user command to physical movement. In a future ROS 2 integration, a node could publish movement commands, a hardware interface could pass those commands to the PiDog, and a separate node could log responses for troubleshooting.
