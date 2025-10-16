Welcome to the Duckietown-LX Coursework Wiki!

A dedicated GitHub Wiki for the ETH Zurich Course to serve as a comprehensive personal journal for documenting the theoretical concepts, practical implementations, and performance tuning required to achieve autonomous navigation on the Duckiebot platform.

| Repository | baqwas/duckietown-lx | 
|------------|----------------------| 
| Course | ETH Zurich Duckietown Course (_Autonomous Driving_) | 
| Goal | To create a comprehensive, well-documented resource covering core robotics principles used in the LX environment, supporting a deep learning and practice exercise. | 

## Project Overview and Objectives 
The primary objective of this wiki is to maintain a detailed, accessible record of my journey through the Duckietown coursework. Each section (page) documents a specific module, linking theory with practical code and results. 
### Key Objectives 
1. **Theory to Practice:** Clearly explain the mathematical and algorithmic basis for each module (e.g., pinhole camera model, homography, kinematic models). 
2. **Code Implementation:** Provide snippets and references to the specific code in the repository that implements the logic. 
3. **Parameter Tuning:** Record final parameters, calibration values, and tuning logs crucial for robust performance. 
4.  **Troubleshooting:** Document common issues encountered and their final resolutions. 

## Wiki Structure and Navigation 
As I progress through the coursework, new pages will be added corresponding to major concepts and labs. Use the sidebar to navigate the evolving curriculum. 

### Core Modules (Pages to be Added) 


| Module | Description | Key Deliverables |
| :--- | :--- | :--- |
| **Kinematics & Control** | Understanding the differential-drive kinematic model and implementing basic open-loop and closed-loop speed controllers. | Forward/Inverse Kinematics implementation, Wheel Encoder data processing. |
| **Camera Calibration & Homography** | Calibrating the Duckiebot camera using planar homography (e.g., Zhang's method) to transform 2D pixel coordinates to 3D ground plane coordinates. | Intrinsic Matrix **(K)**, Distortion Coefficients, Homography Matrix **(H)**. |
| **Lane Following** | Implementing perception pipelines (color filtering, Canny, Hough) to detect lane lines and using a control law (e.g., Pure Pursuit or Stanley) for robust lane centering. | Vision pipeline, Lane filter parameters, Controller gain tuning. |
| **Localization & Mapping (SLAM)** | Advanced topics including pose estimation, odometry, landmark detection, and simultaneous localization and mapping in the Duckietown environment. | **Map Generation**, Pose correction results, EKF/Particle Filter implementation details. |
| **Traffic Rules & Finite State Machine** | Implementing decision-making logic using a Finite State Machine (FSM) to handle traffic lights, stop signs, intersections, and yielding. | FSM transition diagram, State logic implementation. |

## Starting Point: Camera Calibration 
The foundational step for autonomous navigation is **Camera Calibration**. The page dedicated to this topic will cover: 
* The Pinhole Camera Model. 
* The role of Homography in planar calibration. 
* The resulting **Intrinsic Matrix ($\mathbf{K}$)** and **Distortion Coefficients ($\mathbf{D}$)**. 

I invite you to follow along as this project grows into a comprehensive technical resource.

* [Dependencies Installation](https://github.com/baqwas/duckietown-lx/wiki/Dependencies-Installation) 
* [Duckiematrix](https://github.com/baqwas/duckietown-lx/wiki/Duckiematrix) 
* [Assembly](https://github.com/baqwas/duckietown-lx/wiki/Assembly) 
