# ### **Project Overview**

--> The primary motive of our project 'Secure My Car' is to develop a data acquisition system on the client side ensuring car safety and security. Two TIVA boards are used to interface 3 sensors-Ultrasonic sensor(on TIVA C series 123G board), Fingerprint sensor (GT-521F32) and Temperature Sensor (TMP - 102) (on TIVA C series 1294). 

--> After fingerprint recognition, the Tiva boards send the acquired data on the Beaglebone Black multithreaded server using UART communication. 

--> The server receives the sensor data and logs this data onto the third Beaglebone Black client. The third Beaglebone client handling the data logging system will communicate with the Beaglebone server using server-client socket communication.

### # Demo Video Outline

See [video](https://drive.google.com/file/d/11cK_nFtWrPDujW3cumuaW-U_4qPc-yLk/view?usp=sharing) 
The video explains the functionality of the tasks accomplished by Atharv in this project 
1) Buildroot Environment Setup for BeagleBone Client.
2) Fingerprint Sensor GT521F32 Interfacing with the Tiva TM4C1294XL Client 1 and Configuring UART3 for it
2) Writing a FreeRTOS Application for interacing and integrating TMP102 sensor and Fingerprint sensor to send data to BeagleBone Server
4) Developing a BeagleBone Client to communicate with BeagleBone Server through Socket Communication
between BeagleBone Server-Client using Ethernet Communication (eth0)
5) Establishing a Data Logging System on the BeagleBone Client to store the segregated sensor readings along with timestamps in the seperate files of /tmp directory


### # Challenges Faced

1) While Interfacing the Fingerprint sensor , I faced the challenge of transferring the Packets with correct parameters to evoke the Fingerprint Capturing and Identifying Functions for matching the Car owner's Fingerprint
2) While Establishing the Socket Communication between the BeagleBone Server and Client, I faced the problem of configuring the appropriate IP addresses for the Ethernet ports (eth0) of the BeagleBone Boards 
3) While Developing the FreeRTOS Application for the Tiva TM4C1294XL Client, I had to leverage and search alot for the FreeRTOS_demo sample project outside the CCS libraries since neither Texas Instruments nor FreeRTOS had the FreeRTOS Demo application for the TM4C1294XL Board and provided the demo application for 123GXL board onlt ( which wasn't Functioning properly for 1294xl Board)
4) On my BeagleBone Client side, I faced the issue of matching the timing requirements with the BeagleBone Server and segregate the data coming from server into Temperature data and Ultrasonic data and logging them seperately


### # Lessons Learnt

1) Learnt that it is a better practice to use Semaphore Locking Mechanisms instead of Global Flags to protect the critical sections and execute the conditional tasks 
2) Learnt about the Physical Layer of TCP model while configuring Ethernet connection between BeagleBone Server and Client and also some Networking Concepts like DHCP, Static IP, Subnetting etc
3) Learnt to use Queues for implementing successful Intertask Communication using xQueueSend , xQueueReceive and xQueueReset Functions
4) Learnt about adding UART patches, using tools like SCP while implementing Linux Kernel Development