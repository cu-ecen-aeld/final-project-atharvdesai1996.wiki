# Overview

This page gives an overview of my contribution to the AESD final project:[Secure my Car](https://github.com/cu-ecen-5013/final-project-atharvdesai1996/wiki/Project-Overview)

# Video Outline

The Video demonstrates working of:
* Tiva client 1 (Fingerprint sensor and Temperature sensor)
* Tiva client 2 (Ultrasonic sensor with feedback system)
* Multithreaded server application (Beaglebone Client)using UART communication with TIVA boards
* Data logging client application (Beaglebone Server)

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



