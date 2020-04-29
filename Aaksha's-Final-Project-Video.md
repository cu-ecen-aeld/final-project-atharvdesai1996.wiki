# Overview
This Wiki page contains the Aaksha's Contribution to the project SECURE MY CAR along with Demo Video.

# Demo Video Outline
[See video](https://drive.google.com/file/d/1WCSUZky4OJa5t0SUnzam6W4VJRSXFN7J/view?usp=sharing)
This video covers the following aspects of the project:
* Buildroot set up for Beaglebone Black
* Interfacing temperature sensor TMP102 with the TIVA TM4C1294XL Client 1
* Setting up communication between Beaglebone Server and Client through eth0 of Beaglebone
* Implementing Multithreaded Server
* Configuring UART 4 for TIVA TM4C1294XL Client 1 
* Integration of the all the three clients with the Beaglebone server

# Challenges Faced
* I faced issue while setting up buildroot for beaglebone black since I had missed out on adding a package due to which the image did not boot up. 
* I had to configure the network interface to set up communication between the beaglebone server and the client.
* Faced timing issue while sending data from the server and client through socket.
* I had to configure UARTprintf for TIVA TM4C1294XL as I couldn't debug my I2C code without it.

# Lessons Learnt
* I learnt about different network interfaces for communicating between server and client through TCP/IP socket.
* Learnt how to configure UART port for TIVA TM4C1294XL.
* I also learnt that inorder to ensure secure UART communication between the boards, the readings received from UART of different boards can be differentiated with the help of data packets.
* Learnt different ways of testing the code during it's development stage by emulating the project environment. 
* Implemented locking mechanism inorder to ensure data safety.
* Buildroot set up for Beaglebone.


