# Overview

This page gives an overview of my contribution to the AESD final project:[Secure my Car](https://github.com/cu-ecen-5013/final-project-atharvdesai1996/wiki/Project-Overview)

# Video Outline
[See video](https://drive.google.com/file/d/1WCSUZky4OJa5t0SUnzam6W4VJRSXFN7J/view?usp=sharing)
The Video demonstrates working of:
* Ultrasonic sensor with feedback system(motor interfaced)
* UART communication between TIVA and Beaglebone boards
* FreeRTOS-Implementation of Message Queues

# Challenges

The most challenging parts I worked on in this project were:-

* Receiving data on the Beaglebone side using UART communication between TIVA and Beagle Black running Buildroot.
* Learning about the device tree overlay and enabling patches when setting up the UART on Beaglebone Black.
* Inter-process communication

# Lessons Learned

* Setting up Buildroot on Beaglebone Black
* Patch addition to Buildroot on Beaglebone Black for interfacing devices.
* FreeRTOS on TIVA board-implementing message queues
* Interfacing Ultrasonic sensor with TIVA board.
* Board to Board communication between Beaglebone Black and TIVA using UART.
* Interprocess communication: Message Queues



