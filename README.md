# Robotics Projects — Semester 3

This repository is a record of two robots built by **Team 19** for a Semester 3 robotics project: an **autonomous maze solver** and a **Wi-Fi-controlled Robo War vehicle**. It contains project photos and videos of the robots operating.

> The Maze Solver is autonomous: it senses maze boundaries and chooses movements on its own. Robo War is manually driven: an operator sends commands from a phone over the robot's local Wi-Fi network.

## Contents

- [Autonomous Maze Solver](#autonomous-maze-solver)
- [Robo War](#robo-war)
- [Media and repository files](#media-and-repository-files)
- [Team and project context](#team-and-project-context)

---

## Autonomous Maze Solver

### Purpose and environment

The Maze Solver, named **FRIEND ROBO** in the project report, was designed to travel through a maze formed by black boundary lines on a white floor. The black lines represent walls; the robot must find a route through the open white corridors. The aim is to navigate without someone continuously steering it, respond when a corridor is blocked, and avoid wasted or repeated movements.

The report describes a competition layout with corridors about 35–40 cm wide, a maximum robot footprint of 30 × 30 cm, and a maximum permitted weight of 3 kg. It records the robot as approximately 25 cm wide.

### How the navigation works

The robot repeatedly senses its position relative to the black boundaries and uses those readings to choose its next movement. In ordinary movement it proceeds through the clear corridor at a controlled speed. When a boundary is detected, it changes course or starts a recovery action rather than continuing blindly.

The navigation software can use several recovery approaches described in the report:

1. **Correct direction early:** If one front side detects a boundary, the robot makes a controlled adjustment to move away from it.
2. **Recover from a blocked front:** If the path ahead is blocked, it can reverse for a monitored interval, then test whether moving forward is possible.
3. **Try another route:** It can choose an alternative turn, or undo a recent turn and try a different direction.
4. **Handle difficult boundary patterns:** Additional recovery logic addresses same-side, diagonal, rear, and multiple-boundary detections.
5. **Remember and detect repetition:** A short software movement history helps identify repeated patterns, possible loops, and dead ends so the robot can try another path.

The controller is described as a finite-state machine: it continues checking sensor information while managing movement, timing, recovery, and diagnostics. Turning and travel are estimated using timed motor actions; the report notes that the robot does not use wheel encoders or a gyroscope. Actual movement can therefore vary with battery voltage, motor speed, friction, and floor conditions. The report recommends further calibration and physical testing to improve turning accuracy and evaluate completion time.

### Reported advantages

- Navigates without continuous human steering.
- Detects maze boundaries in real time and responds to different boundary patterns.
- Uses controlled forward speed and stronger turning action to help reduce overshooting.
- Can reverse, probe ahead, try alternative turns, and recover from dead ends.
- Keeps a software movement history to help recognize repeated paths.
- Includes manual calibration and diagnostic support.

![Maze Solver project photo](images/project-robot.jpg)

**Video:** [Watch the Maze Solver demonstration](<Maze Solver/maze.mp4>)

---

## Robo War

### Purpose and overview

**ROBO WAR** is a four-wheel-drive robot designed for manually controlled movement and responsive turns. Unlike the Maze Solver, it does not choose its route autonomously: an operator connects a phone to the robot and commands it through a web page. The project combines a wireless control system, two independently controlled motor groups, and a four-wheel mechanical platform.

### Hardware configuration

| Part | Configuration and role |
|---|---|
| **ESP32 DevKit Type B** | Main controller. Creates the robot's Wi-Fi access point, receives control requests, and sends direction, PWM, and enable signals to the drivers. |
| **Four Rhino GB37 geared DC motors** | 12 V motors, one per wheel. Their gearboxes reduce rotational speed and increase output torque. |
| **Two BTS7960 motor-driver modules** | One module drives the two motors on the left; the other drives the two motors on the right. They switch motor power in response to ESP32 signals. |
| **Four 70 mm wheels** | Provide the four-wheel-drive contact with the floor and traction for movement. |
| **Rechargeable battery** | Supplies the main electrical power, including motor power. |
| **DC-DC buck converter** | Reduces battery voltage to approximately 5 V for the driver logic supply. |
| **Chassis** | Supports the motors, battery, controller, and drivers. The layout aims to balance the vehicle, secure the components, and leave space for wiring and maintenance. |
| **Power and mode switches, connecting wires** | Provide power and mode selection and connect the electrical system. The report specifies a shared common ground between electronic modules. |
| **Optional front bumper or attachment** | Removable front protection that can be changed without rebuilding the chassis. |

The left pair of motors is treated as one drive group and the right pair as another. This arrangement provides four-wheel drive while allowing the controller to vary direction and speed by side. The report also notes that motor power wiring should be kept apart from low-voltage signal wiring where practical.

### How to operate it

1. Switch on the robot. The battery supplies the system, and the buck converter provides the regulated logic voltage.
2. The ESP32 starts a local Wi-Fi access point named **`RoboWar_ESP32`**.
3. Connect a phone to that network. It is the robot's own network and does **not** provide internet access.
4. Open **`http://192.168.4.1`** in the phone's browser. No separate application is required.
5. Press **START / ARM MOTORS** before issuing movement commands.
6. Use the direction buttons and speed slider to drive. Releasing a direction button sends a stop command. Use **STOP** for an immediate stop or **DISARM MOTORS** to disable the motors.

### How the control system works

The mobile browser sends each control request to the ESP32 over the local Wi-Fi connection using HTTP. The ESP32 interprets the requested direction and speed, then generates PWM and enable signals for the BTS7960 driver modules. Each driver supplies power to its side's two motors.

The robot uses **differential drive** and has no separate steering mechanism. When both sides turn forward, the robot moves forward; reversing both sides moves it backward. Driving the left and right sides in opposite directions makes it rotate in place. Other combinations of left- and right-side motion produce turns.

The speed slider sets a PWM value from **0 to 255**. This is a control level, not a guaranteed physical speed: actual wheel speed also depends on battery voltage, load, gearbox, and friction.

The browser control page described in the report includes:

- START / ARM MOTORS
- FORWARD, BACKWARD, LEFT, and RIGHT
- STOP and DISARM MOTORS
- Adjustable speed slider
- Motor operating-status display

Safety behavior includes an emergency stop, driver-enable control, and automatic stopping when valid movement commands stop arriving.

### Development notes and applications

The report records an initially unstable BTS7960 logic supply caused by a loose buck-converter connection; the converter was adjusted to about 5 V and the wiring corrected. The driver enable signals also needed correction so the motors activated when the ARM command was received. Careful component placement was needed to balance the robot and provide room for wiring. During operation, the phone must remain connected to the robot's Wi-Fi network.

The report identifies educational demonstrations and experiments with wireless vehicle control, four-wheel drive, differential-drive navigation, and motor-control algorithms as applications. The ESP32-based platform can also be extended with future autonomous features.

### Reported advantages

- Phone-based control through a standard browser; no dedicated app is required.
- Four-wheel drive and traction across all four wheels.
- Independent left- and right-side motor control.
- Adjustable PWM output.
- A compact, reusable platform with room for future robotics work.

![Robo War project photo](images/project-robot.jpg)

### Robo War videos

- [Full Robo War video](<Robo War/full video.mp4>)
- [Round 1](<Robo War/round1.mp4>)
- [Round 2](<Robo War/round2.mp4>)
- [Round 3](<Robo War/round3.mp4>)
- [Round 5](<Robo War/round5.mp4>)

---

## Media and repository files

- `Maze Solver/maze.mp4` — Maze Solver demonstration.
- `Robo War/full video.mp4` — Full Robo War recording.
- `Robo War/round1.mp4`, `round2.mp4`, `round3.mp4`, `round5.mp4` — Individual round recordings.
- `images/project-robot.jpg` — Project photo displayed in both sections.

The MP4 videos are tracked using [Git LFS](https://git-lfs.com/) because of their file sizes.

## Team and project context

**Team 19** — Department of Artificial Intelligence and Data Sciences.

This README is a readable summary of the team's project report, *Building a Robot: Autonomous Maze Solving Robot & Robo War*. The Maze Solver section intentionally describes the navigation approach and reported advantages without listing its component specifications. The Robo War section includes its reported hardware configuration and operation details.
