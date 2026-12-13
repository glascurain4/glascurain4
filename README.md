# Gabriel Lascurain

Robotics and Digital Systems Engineering student at Tecnológico de Monterrey, Mexico. I'm on a year exchange at Hochschule Karlsruhe WS26-SS27.

Right now I work in the driverless team of [High Speed Karlsruhe](https://www.highspeed-karlsruhe.de) (Formula Student) with ROS 2, C++ and Python. Before that I spent a year at GE Aerospace as a Hardware Avionics Intern.

Here I share some of the projects I had the opportunity to work on, from academic/professional to more personal ones :)

<table>
  <tr>
    <td width="50%"><img src="unaq_crop.jpg" alt="Gabriel at UNAQ during NASA Space Apps Challenge 2025"><br></td>
    <td width="50%"><img src="group_crop.jpg" alt="Gabriel with friends after presenting their FPGA project"><br></td>
  </tr>
</table>

## Projects

<table>
  <tr>
    <td width="45%"><a href="https://github.com/glascurain4/puzzlebot-autonomous-nav"><img src="https://github.com/glascurain4/puzzlebot-autonomous-nav/raw/main/docs/img/demo.gif" alt="PuzzleBot driving the track"></a></td>
    <td>
      <h3><a href="https://github.com/glascurain4/puzzlebot-autonomous-nav">PuzzleBot autonomous navigation</a></h3>
      Line following with OpenCV, traffic light and sign detection with a YOLOv8 model we trained on our own dataset, and a ROS 2 node that turns both into velocity commands. It finished the official Manchester Robotics track with no intervention.
      <br><br><sub>ROS 2 Humble · Jetson Nano · micro-ROS · YOLOv8 · OpenCV</sub>
    </td>
  </tr>
  <tr>
    <td width="45%"><a href="https://github.com/glascurain4/tello-uav-visual-tracking"><img src="https://github.com/glascurain4/tello-uav-visual-tracking/raw/main/docs/img/ros2_session.gif" alt="Live ROS 2 session: terminals, mask, HSV trackbars and the camera view while the Tello follows the target"></a></td>
    <td>
      <h3><a href="https://github.com/glascurain4/tello-uav-visual-tracking">Tello UAV visual tracking</a></h3>
      A DJI Tello that finds a colored target and holds it centered and at a fixed distance, with proportional control on yaw, altitude and range. Built twice, as one script and as ROS 2 driver, vision and control nodes, with low battery and height fail-safes.
      <br><br><sub>ROS 2 · OpenCV · Python · djitellopy</sub>
    </td>
  </tr>
  <tr>
    <td width="45%"><a href="https://github.com/glascurain4/Valeo-ULS-Simulation"><img src="https://github.com/glascurain4/Valeo-ULS-Simulation/raw/main/images/pcb_assembled.jpg" alt="Assembled sensor box PCB"></a></td>
    <td>
      <h3><a href="https://github.com/glascurain4/Valeo-ULS-Simulation">ULS sensor fault box, with Valeo</a></h3>
      A relay box that injects shorts and open circuits into the ultrasonic parking sensor lines of an ECU, so its diagnostics can be tested without touching the harness. Custom 12-relay PCB, ATmega328P firmware over UART and a FastAPI web interface. We demoed it to Valeo's engineers.
      <br><br><sub>PCB design · ATmega328P · C · FastAPI</sub>
    </td>
  </tr>
</table>

More projects

- [CLARA pre-triage robot](https://github.com/glascurain4/clara_pre-triage_robot). An ESP32 robot driven over MQTT that measures heart rate, SpO₂, temperature and weight, with Node-RED and a web app for the kiosk, a live dashboard and a shareable result with a QR code. 3D-printed body.
- [DIANA](https://github.com/glascurain4/diana_nasa_spaceapps2025). Our project for the "A World Away: Hunting for Exoplanets with AI" challenge at NASA Space Apps 2025, 2nd place at the Querétaro local event. A dashboard that classifies exoplanet candidates from Kepler and TESS data with LightGBM models. FastAPI backend, React frontend.
- [AES-128 in VHDL](https://github.com/glascurain4/Hardware-Encryption-Decriptyon-AES). Encryption and decryption on an FPGA for a course project. I led the InvShiftRows module, and we presented it to Intel México.

## What I'm working on

- At High Speed Karlsruhe I parallelized the ground segmentation of our LiDAR pipeline, which cut its runtime by 53% in a first iteration, and set up a tf2 transform tree with a URDF of the car. The team's code is private.
- A small indoor drone, built from scratch with a friend.

## Tools

C++ · Python · C · VHDL · MATLAB<br>
ROS 2 · OpenCV · PyTorch · YOLOv8 · LiDAR point clouds<br>
Jetson Nano · ESP32 · ATmega328P · Raspberry Pi · Vivado · KiCad · Proteus

## Contact

[LinkedIn](https://www.linkedin.com/in/gabriel-lascurain-b85288337) · laga1011@h-ka.de · a01707236@tec.mx
