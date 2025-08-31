---
title: "Intelligent Robotics & Aotonumous Systems"
excerpt: "During my role as a Deep Learning Engineer at Infore Enviro Robotic Co., Ltd., I developed and deployed a suite of ROS-based perception and navigation modules for autonomous and service robots. My work focused on creating algorithms that integrate data from LiDAR, laser scanners, RGB-D cameras, and computer vision models to enable reliable navigation in structured and dynamic environments.<br/><img src='/images/infore/parkinglotDet.png'>"
collection: portfolio
---

**Work Experience:**  
Deep Learning Engineer @ Infore Enviro Robotic Co., Ltd.

**Overview:**  
During my role as a Deep Learning Engineer at Infore Enviro Robotic Co., Ltd., I developed and deployed a suite of ROS-based perception and navigation modules for autonomous and service robots. My work focused on creating algorithms that integrate data from LiDAR, laser scanners, RGB-D cameras, and computer vision models to enable reliable navigation in structured and dynamic environments.

These projects demonstrate my ability to:
- Design and implement core robot perception algorithms for tasks such as wall tracing, obstacle detection, parking slot localization, and lane tracking.
- Optimise algorithms in C++ and TensorRT to ensure real-time performance on embedded robotic platforms.
- Bridge research and deployment by delivering field-tested solutions that supported robust, mission-ready autonomy in real-world applications.

<div style="display: flex; justify-content: space-between; align-items: center;">
    <img src="/images/infore/IMG_4014.JPG" alt="Image 4014" style="width:20%; object-fit:contain;">
    <img src="/images/infore/IMG_4015.JPG" alt="Image 4015" style="width:36%; object-fit:contain;">
    <img src="/images/infore/IMG_4016.JPG" alt="Image 4016" style="width:36%; object-fit:contain;">
    <img src="/images/infore/IMG_4017.JPG" alt="Image 4017" style="width:20%; object-fit:contain;">
</div>

## Wall Tracing
I implemented a ROS package that enables wall localization and wall-following functionality using laser scanner data. It is designed for mobile cleaning robots and similar platforms that require reliable wall-following navigation in structured environments.

<img src='/images/infore/walltrace.png' style='width:60%;'>


## Obstacle Detection
Developed a ROS module that provides obstacle detection functionality for cleaning and service robots. The system integrates laser scanner data with RGB-D point clouds to detect walls and obstacles, enabling safe and reliable robot navigation in dynamic environments.

<div style="display: flex; justify-content: space-around;">
    <img src="/images/infore/ObstacleDetection1.png" alt="Obstacle Detection 1" style="width:45%;">
    <img src="/images/infore/ObstacleDetection2.png" alt="Obstacle Detection 2" style="width:45%;">
</div>

## Parking Lots Localization
Developed a ROS-based tool for automated detection and localisation of parking slots using computer vision and sensor fusion techniques. The system was designed to integrate seamlessly into robotic and autonomous driving platforms, supporting precise navigation and parking maneuvers in structured environments.

<img src='/images/infore/parkinglotDet.png'>

## Road & Lane Tracking
vision-based lane & side tracking algorithm written in CPP with TensorRT using fscn model for ROS.

<div style="display: flex; justify-content: space-between; align-items: center;">
    <img src="/images/infore/lane1.jpg" alt="Image 4014" style="width:50%; object-fit:contain;">
    <img src="/images/infore/lane3.jpg" alt="Image 4016" style="width:50%; object-fit:contain;">
</div>
<div style="display: flex; justify-content: space-between; align-items: center;">
    <img src="/images/infore/lane2.jpg" alt="Image 4015" style="width:50%;">
    <img src="/images/infore/IMG_20220705_162713.jpg" alt="Image 4017" style="width:50%;">
</div>