
# Overview
The primary motive of our project 'Secure My Car' is to develop a data acquisition system on the client side ensuring car safety and security. Two TIVA boards are used to interface 3 sensors-Ultrasonic sensor(on TIVA C series 123G board), Fingerprint sensor (GT-521F32) and Temperature Sensor (TMP - 102) (on TIVA C series 1294). After fingerprint recognition, the Tiva boards send the acquired data on the Beaglebone Black multithreaded server using UART communication. The server receives the sensor data and logs this data onto the third Beaglebone Black client. The third Beaglebone client handling the data logging system will communicate with the Beaglebone server using server-client socket communication. 

![Block Diagram](https://github.com/cu-ecen-5013/final-project-atharvdesai1996/blob/master/Aesd_project/BD.png)

# Target Build System
We are using Buildroot Build System.

# Hardware Platform

1. Beaglebone Black - 2  (One for the client and one for server)
2. TIVA C series TM4C1294 Board (used to interface Temperature sensor and Fingerprint sensor) 
3. TIVA C series TM4C123G Board (used to interface Ultrasonic sensor)

 [Supported Hardware](https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Supported-Hardware).


# Open Source Projects Used
FreeRTOS for TIVA Client
Enabling UART on BeagleBone Black -https://github.com/cu-ecen-5013/buildroot-assignments-base/wiki/Enabling-UART-on-BeagleBone-Black

# Previously Discussed Content
1. Aesdsocket server code for developing multithreaded Beaglebone server 
2. Buildroot 
3. Socket Programming

# New Content
We have planned to implement the following tasks:
1. Server-client socket communication between Beaglebone server and client.
2. Multithreaded server implementation and UART communication with TIVA client.
3. TIVA clients interfacing with sensors like Ultrasonic distance sensor (HC-SR04), Fingerprint sensor (GT-521F32) and Temperature Sensor (TMP - 102)
4. FreeRTOS on TIVA board to interface sensors
5. Data Logging system on Beaglebone client
6. Inter-process communication: Message Queues

# Shared Material
TIVA FreeRTOS board configuration from Real Time Embedded System Course.

# Source Code Organization

Buildroot Repository will be hosted at https://github.com/cu-ecen-5013/final-project-aakshajaywant.git
(We are manually running our server and client application. Hence no init scripts were needed. Therefore we do not have two different repositories for server and the client)
 
Application code will be hosted in a repository at https://github.com/cu-ecen-5013/final-project-atharvdesai1996.git

Client 3 application code will be hosted at https://github.com/cu-ecen-5013/final-project-ruchaborwankar.git
 
# Update
## Motor Replaced by LED in feedback system

Instead of the motor which got damaged in testing after sprint 2, a replacement for the motor was not possible so LED is used instead.

# Group Overview

## Team project members:

1. Aaksha Jaywant  --> Multithreaded server on Beaglebone, Partial Buildroot setup on a BeagleBone, Sensor interfacing on one TIVA client
2. Atharv Desai    --> Logging system Client on Beaglebone, Partial Buildroot setup on a BeagleBone, Sensor interfacing on one TIVA client
3. Rucha Borwankar --> UART communication between TIVA and Beaglebone, FreeRTOS development, Ultrasonic sensor and motor interfacing, implementing a feedback system

# Schedule Page
[Schedule](https://github.com/cu-ecen-5013/final-project-atharvdesai1996/wiki/Schedule)