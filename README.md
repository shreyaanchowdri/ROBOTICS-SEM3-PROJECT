# Robotics Semester 3 Projects

This repository presents two projects developed by Team 19: an autonomous maze-solving robot and a Wi-Fi-controlled Robo War robot. It includes project photos and video demonstrations.

## Autonomous Maze Solver

The maze-solving project explores autonomous navigation through corridors bounded by black lines on a white surface. The robot senses its surroundings, makes movement decisions, and navigates without continuous human steering. Its navigation approach is designed to respond to boundaries, recover from blocked paths, and reduce unnecessary movement.

### Advantages

- Navigates autonomously without continuous human control.
- Uses a compact four-wheel design.
- Detects boundaries in real time.
- Responds to different sensor conditions.
- Uses controlled forward movement and additional turning power.
- Supports alternative turns and recovery strategies.
- Remembers previous movements in software.
- Can detect possible repeated paths and dead ends.
- Includes manual calibration and diagnostic support.

![Maze Solver robot](images/project-robot.jpg)

[Watch the Maze Solver demonstration](<Maze Solver/maze.mp4>)

## Robo War

Robo War is a four-wheel-drive robotic vehicle designed for responsive movement and wireless operation. An ESP32 creates its own Wi-Fi access point, allowing an operator to connect with a phone and control the robot from a web page in a browser. No internet connection or separate mobile app is required.

### Hardware and Design

The robot uses an ESP32 DevKit Type B, four Rhino GB37 12 V DC geared motors, two BTS7960 motor-driver modules, four 70 mm wheels, a rechargeable battery, a DC-DC buck converter, power and mode switches, and a chassis. The motors are arranged as left and right pairs for four-wheel drive. The chassis supports the electronics and battery while keeping the robot balanced and accessible for maintenance. The front can take a removable protective bumper or attachment.

### Controls and Working Principle

The ESP32 hosts the `RoboWar_ESP32` Wi-Fi network and serves a control page at `192.168.4.1`. A phone connects to that network and sends commands through its browser. The ESP32 processes the commands and controls the BTS7960 drivers, which power the motors.

The interface provides START/ARM, DISARM, STOP, forward, backward, left, and right controls, a speed slider, and a motor-status display. Speed is adjustable using PWM values from 0 to 255. The robot uses differential drive: the two motors on each side work together, and changing the direction of the left and right pairs enables forward and reverse movement and turns. Releasing a direction button sends a stop command. Safety features include motor arming and disarming, an emergency stop, driver enable controls, and automatic stopping when movement commands stop arriving.

### Applications and Advantages

The platform supports robotics demonstrations and experiments with wireless vehicle control, four-wheel drive, differential-drive navigation, motor-control algorithms, and future autonomous features. Its advantages include:

- Mobile-phone control through a browser, with no separate app.
- Four-wheel drive for traction.
- Independent control of the left and right motor groups.
- Adjustable PWM speed.
- A compact, reusable, expandable electronics platform.

### Development Challenges

The project report describes resolving an unstable BTS7960 logic supply by adjusting the buck converter and correcting loose wiring. The motor-driver enable signals also needed correction so the drivers activated properly when armed. Wireless control requires the phone to remain connected to the ESP32 network, which does not provide internet access. Component placement required care to balance the robot and leave room for wiring.

![Robo War robot](images/project-robot.jpg)

### Video Demonstrations

- [Full Robo War video](<Robo War/full video.mp4>)
- [Round 1](<Robo War/round1.mp4>)
- [Round 2](<Robo War/round2.mp4>)
- [Round 3](<Robo War/round3.mp4>)
- [Round 5](<Robo War/round5.mp4>)

## Repository Contents

- `Maze Solver/` — Maze Solver video demonstration.
- `Robo War/` — Full Robo War video and round recordings.
- `images/project-robot.jpg` — Project photo used in both sections.

MP4 videos are tracked with [Git LFS](https://git-lfs.com/) because of their file sizes.

## Team

Team 19 — Department of Artificial Intelligence and Data Sciences.
