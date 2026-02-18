# 🤖 NED2 Robot Arm – Pick & Place / Pick & Sort

## Overview
A smart robotic pick-and-place system designed for an industrial production line using the **NED2 collaborative robotic arm**.  
The system integrates a conveyor belt, vision-based detection, motion planning, and gripper control to automatically pick objects and place/sort them into target locations.

## Key Features
- Conveyor-based object handling (start/stop control)
- Vision-based object detection (shape/color + pose estimation)
- Pick-and-place execution with safe intermediate poses
- Pick-and-sort scenario: detect cube → pick → place into bucket → return home
- Multi-tool selection concept (Gripper / Vacuum / Electromagnet) for different materials

## System Workflow
1. Initialize system and tools, scan conveyor
2. Move objects into workspace using conveyor
3. Detect object presence (sensor input / DI)
4. Stop conveyor
5. Move robot to observation pose
6. Vision pick to obtain object pose
7. Pick object using gripper (or fallback pick pose)
8. Move through safe intermediate pose
9. Place object into target bucket/bin
10. Return home and resume conveyor

## Working Scenarios
- **Standard pick-and-place** for packaging (uniform objects)
- **Pick-and-sort demo** in lab environment (object → bucket)
- **Multi-tool selection** idea for handling plastic/glass/metal objects

## Tools & Technologies
- Niryo NED2 robot arm + Niryo Studio blocks
- Vision workspace + color/shape detection
- Conveyor integration + proximity sensor (DI input)
- ROS2-based integration concepts (communication & control)
