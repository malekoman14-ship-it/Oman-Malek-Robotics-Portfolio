# Oman Malek | Robotics Course Portfolio

**ITAI 2374 · Robot Operating Systems & Platform · Houston City College**

This portfolio documents my hands-on robotics coursework using the SunFounder PiDog and Raspberry Pi 5. I worked on assembling and wiring the quadruped, calibrating its legs, and testing movement through Python functions and the SunFounder Controller app. Later labs explored how speech recognition and language models can translate a spoken request into a supported robot action.

## Featured work

- [Midterm PiDog demonstration](Midterm/) — A timestamped walkthrough of posture changes, floor movement, and the classroom camera view.
- [Raspberry Pi 5 hardware presentation](Module%2003%20Introduction%20to%20Computer%20Vision%20and%20Image%20Processing/A03_RaspberryPi5_Presentation_Trilok_Oman_Rauf_ITAI2374.pptx) — My assigned slides covered ports, networking, power, cooling, and how sensing, processing, and actuation work together on the PiDog.
- [Voice interaction and language-model integration](Module%2011%20Human-Robot%20Interaction%20%28HRI%29%20%26%20Safety/Lab_11_and_12_Report.docx) — I compared speech tools, tested local and cloud models, and adjusted the action parser. The report records standing, tail wagging, and push-ups, along with errors caused by noisy speech and inconsistent output formatting.
- [Final project overview](Module%2015%20Course%20Review%20%26%20Modern%20Trends/) — Our team built a dashboard that sends commands to the PiDog. The module outlines how to evaluate the demo and document safety, privacy, and accessibility considerations.

## Modules

| Module | Work documented |
| --- | --- |
| [01 · Introduction to Robotics and Autonomous Systems](Module%2001%20Introduction%20to%20Robotics%20and%20Autonomous%20Systems/) | Robotics glossary, PiDog assembly, software setup, and initial leg calibration. |
| [02 · Sensors and Perception](Module%2002%20Sensors%20and%20Perception/) | Servo wiring lab and a Boston Dynamics Spot case study on sensors, autonomy, and safety. |
| [03 · Introduction to Computer Vision and Image Processing](Module%2003%20Introduction%20to%20Computer%20Vision%20and%20Image%20Processing/) | PiDog camera setup and a team Raspberry Pi 5 hardware presentation with a face-tracking example. |
| [04 · Robot Kinematics & Motion](Module%2004%20Robot%20Kinematics%20%26%20Motion/) | Four-leg calibration, joint alignment, and how servo commands translate into movement. |
| [05 · Actuators and Control Systems](Module%2005%20Actuators%20and%20Control%20Systems/) | Actuator tests that compared commanded movement with the robot’s physical response. |
| [06 · Path Planning and Navigation](Module%2006%20Path%20Planning%20and%20Navigation/) | Basic movement tests and a proposed waypoint exercise for checking navigation. |
| [07 · Object Detection & Recognition](Module%2007%20Object%20Detection%20%26%20Recognition/) | SunFounder Python command tests and a proposed link from camera detections to movement. |
| [08 · Robot Learning (Behavior Classification)](Module%2008%20Robot%20Learning%20%28Behavior%20Classification%29/) | Recorded PiDog responses and a proposed method for labeling movement clips. |
| [09 · Localization and Mapping (SLAM)](Module%2009%20Localization%20and%20Mapping%20%28SLAM%29/) | Controller app tests and a proposed position-estimation exercise. |
| [10 · Robot Operating System (ROS 2) and Integration](Module%2010%20Robot%20Operating%20System%20%28ROS%202%29%20and%20Integration/) | Controller-to-hardware integration and a proposed ROS 2 command and logging workflow. |
| [11 · Human-Robot Interaction (HRI) & Safety](Module%2011%20Human-Robot%20Interaction%20%28HRI%29%20%26%20Safety/) | Speech synthesis, Vosk recognition, wake-phrase testing, and safeguards for misheard requests. |
| [12 · Robot Manipulation and Grasping](Module%2012%20Robot%20Manipulation%20and%20Grasping/) | Local and cloud language models, action parsing, and a proposed gripper-control exercise. |
| [13 · Autonomous Systems & Decision Making](Module%2013%20Autonomous%20Systems%20%26%20Decision%20Making/) | Course topic. The folder is reserved for future documentation. |
| [14 · Responsible Trustworthy Robotics](Module%2014%20Responsible%20Trustworthy%20Robotics/) | Multimodal robotics, privacy, accessibility, human oversight, and safe command handling. |
| [15 · Course Review & Modern Trends](Module%2015%20Course%20Review%20%26%20Modern%20Trends/) | PiDog dashboard project, integration testing, presentation planning, and ethics reflection. |

## What I learned

Hardware calibration and software behavior are both part of a successful movement test. I learned to compare what I asked the robot to do with what it actually did, then trace a mismatch back to wiring, calibration, speech recognition, or command parsing. For future tests, I would log the expected action, observed response, and response time, and confirm ambiguous commands before allowing movement.
