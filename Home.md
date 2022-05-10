Welcome to the RASPBERRY_PICO_ELEC wiki!

## Goals

This project aims to 
* Fetch a distance from ultrasonic probe with a raspberry pico
* send fetched distance to serial port and process data received
* turn on/off some diodes depending on distance limit
* set a distance limit

## Programming languages used

* C# .NET 4.8 (computer communication and data processing)
* C/C++ (mostly C) on Raspberry Pico

## Why did we choose those languages ?

* C language suited us so we kept it
* Python language was not usefull and hasn't good interoperability with windows system so we switched for C# language (better interoperability, interface easier done...)