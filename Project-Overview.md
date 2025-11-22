# Remote Temperature/Humidity Controller
## Overview
The motivation of this project is to create a **home environment monitoring & control system**. The complete system contains one central unit that controlls remotely heater/AC and set of remote sensors that measure temperature and humidity. Additional temperature/humidtiy sensor is connected directly to the central unit. User interface consists of display and push-buttons connected to central unit.
The goal of this project is to create basic working version of central unit that collects temperature and humidity from local and remote sensors and sends appropriate commands to heater/AC. All data are presented on display. Using push-buttons user can switch off/on heater/AC and change required temperature.

<img width="843" height="447" alt="image" src="https://github.com/user-attachments/assets/6adbf706-c9f7-45b8-8d98-c33c63803b13" />

As central unit a Raspberry Pi3 is used with Linux. The remote temperature/humidity sensors are based on ESP32 devices (not part of this project) and communicate with the central unit over Bluetooth LE. The commands to heater/AC are sent over WiFi. Other hardware devices connected directly to the central unit uses GPIO (push-buttons), one-wire (sensor) and SPI (display).

## Target Build System
Buildroot is used for this project.

## Hardware Platform
Raspberry Pi3 B+ is used for this project.

## Open Source Projects Used
[Buildroot](https://buildroot.org/) - target build system  
[BlueZ](https://www.bluez.org/) - Bluetooth LE stack

## Previously Discussed Content
The basic [Buildroot setup](https://github.com/cu-ecen-aeld/buildroot-assignments-base/) is used for initial configuration of build system. The developing of new drivers and test scripts refer to content of previous assignments, such as [aesdsocket](https://github.com/cu-ecen-aeld/assignments-3-and-later-woytzek) and [aesd-char-dev](https://github.com/cu-ecen-aeld/assignment-9-woytzek).

## New Content
New drivers are developed for handling push-buttons and communicate with external devices over one-wire and SPI. 

## Shared Material
Not applicable

## Source Code Organization
Code of [Buildroot Repository](https://github.com/woytzek/final-project-buildroot)  
Code of [Drivers and Application](https://github.com/woytzek/final-project-drivers)

## Team project members
woytzek - software development

## Schedule Page
Link to [Project Schedule](https://github.com/users/woytzek/projects/1/views/1)