Welcome to the SCARA-Project wiki!

[[https://github.com/snakeyLlama/SCARA-Project/tree/master/Images/IMG_0543.JPG|alt=Prototype]]

This project proposes a new method to design a Real-Time Selective Compliance Articulated Robot Arm (SCARA) controller. SCARA is a common type of Robot in the manufacturing industry used mainly for pick and place tasks. The mechanical simplicity of this type of robot paired with the high speed and low-cost solutions makes it one of the most popular industrial robots. Real time implementation of control is necessary to react to dynamic environment. 

The SCARA controller designed and implemented as a part of this project is designed keeping robot as the main control objective, along with IIOT as the main information processing technology. The controller consists of two main parts, traditional robot control and IIOT functionality for modern control supporting the industry 4.0 initiative. The traditional control consists of a central controller and a Human Machine Interface (HMI) device to control the robot. The central controller calculates trajectories, Kinematics and some Dynamics. The HMI device is used to provide inputs for operators to move the robot. The IIOT technology is used to upload data to a cloud service to be processed further. It is also used to control the robot using an interface that communicates with the cloud service to send commands to the robot.

[[https://github.com/snakeyLlama/SCARA-Project/tree/master/Images/PCB_2d.PNG|alt=Latest PCB]]

A PCB was developed for the SCARA robot controller. The development was done on Altium Designer 2019 [12]. Version 1 of the PCB consisted of a power regulator, Nucleo 64 board, 5 LEDs, MicroSD card reader, 6 pulse and direction connectors and 2 I/O connectors. The SCARA robot controller designed for this project is named ‘Sierra’. The core aim was to create a robot controller with onboard I/O and pulse and direction output that operates at 24V. On further research a second microcontroller was  added. This microcontroller is required to be capable of connecting to the internet.

[[https://github.com/snakeyLlama/SCARA-Project/tree/master/Images/IMG_0540.JPG|alt=Electrical Cabinet]]

For the development of a cabinet for this project, a generic steel cabinet was used. Holes were drilled into the side panel to fit an Emergency stop (ESTOP) button, a Start/Stop push button and a passthrough for wires to the robot.