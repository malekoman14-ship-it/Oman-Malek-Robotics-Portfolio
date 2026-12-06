# Module 14 · Responsible and Trustworthy Robotics

**Oman Malek · ITAI 2374**

## Modern trends in robotics

This module explored how robots can combine information from cameras, microphones, touch sensors, and joint feedback to make decisions. Robotics foundation models can be adapted for multiple tasks. Simulation can also help teams test a wider range of conditions before deploying a system on physical hardware.

## Responsible design

Adding autonomy makes it more important to test how a robot behaves when its inputs are unclear. I considered how speech and vision errors can affect different users, what information a robot should collect, and when a human needs to take over. Accessibility, transparent feedback, and energy-efficient design also affect who can use a robot and how dependable it is.

## Applying these ideas to PiDog

My earlier voice tests showed that PiDog could receive a movement command from a misheard request. A more responsible design would show what the robot heard, restrict movement to an approved command list, ask for confirmation when a request is unclear, and give the operator an immediate way to stop the robot.
