# Module 04 · Robot Kinematics & Motion

**Oman Malek · ITAI 2374**

## Lab 03 · PiDog leg calibration

For this module, I revisited the movement work from Lab 03. Our team assembled the remaining body parts and calibrated the four legs so they could move correctly and maintain balance. I learned how servo motors control each leg's position and why joint alignment matters for smooth movement.

[Read the Lab 03 report](Lab_03_Report.pdf)

## Assignment 03 · From a command to motion

The [assignment brief](Assignment_3_RaspberryPi5_Hardware_PiDog.pdf) asks us to connect Raspberry Pi 5 hardware to a robotics use case. My assigned slides (5–7) in the [team presentation](A03_RaspberryPi5_Presentation_Trilok_Oman_Rauf_ITAI2374.pptx) covered ports, networking, power, cooling, and the sense–think–act workflow. The slides show how the Pi sends commands through the Robot HAT to move the servos. The team's face-tracking example illustrates how an offset in the camera image can translate into head yaw and pitch commands.

## What I learned

Joint motion depends on both the commanded angle and how the servo is mounted and calibrated. Calibrating the legs made that relationship concrete. I would check each leg's starting position and range of motion before comparing how smoothly the legs move together.
