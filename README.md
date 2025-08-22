# Communication Protocol on BIG8051

## Overview
This project was developed using the BIG8051 microcontroller board in uKeil v5.  
The goal was to implement a serial communication protocol for three nodes connected in a network based on the master slave principle. Communication was achieved through UART1 (RS-232B) and a Satel 1870E radio modem.

The project cannot be executed as a standalone simulation. It requires the physical BIG8051 board a serial port and the modem for testing.

## Files included
Only the following files were developed and modified by Team 1:
- MS-JT.c – Main program
- TxMesajV1.c – Message transmission implementation
- RxMesajV1.c – Message reception implementation
- UserIO.c – User interface (input output management)
- MS-JTv1 - uV5.uvopt – Project configuration file for uKeil v5

Other generated files (objects, listings, options) are not needed for review.

## Requirements
- BIG8051 development board  
- UART1 serial port configured at 9600 Baud 8 data bits even parity 1 stop bit  
- Satel 1870E radio modem  
- uKeil v5 IDE

## Communication protocol
The implemented protocol has the following characteristics (according to the project specification):
- Message format encoded in ASCII hex  
- Message structure includes start character `:`, destination and source addresses, type, initial source, final destination, data length, data, error detection code (LRC), end characters CR and LF  
- Two types of messages:
  - Type 0: query or token message  
  - Type 1: data message containing ASCII text introduced from the user interface  

## Description
The master node coordinates communication between the slave nodes. Messages of type 1 (data) are forwarded by the master to the correct destination slave. Messages of type 0 are used for token passing or interrogation. Error detection is handled through the LRC checksum.  
