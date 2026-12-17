**ELIC 329 · Advanced Digital & Embedded Systems**  
Project 5 - Weekly Progress

[Week 1](./week1.md) | [Week 2](./week2.md) | [Week 3](./week3.md) | [Week 4](./week4.md)

# Week 1 - System Setup and Environment Verification

## 1. Introduction

This week focused on setting up the development environment and getting started with programming the Raspberry Pi Pico. The main goal was to successfully upload and run a basic LED blinking program to verify that the development tools and microcontroller were working correctly.

## 2. Design Summary

Two development environments were explored: Arduino IDE and Visual Studio Code using the Raspberry Pi Pico extension. A basic LED blinking program was created to test GPIO functionality and verify communication between the computer and the Raspberry Pi Pico.

VS Code was also configured with the Pico extension and CMake to build and upload programs to the microcontroller.

## 3. Testing and Results

The LED blinking program was successfully uploaded and tested on the Raspberry Pi Pico. The onboard LED blinked as expected, confirming that the microcontroller was powered, the development environment was configured correctly, and the program was running.

<!-- Add image: ![Raspberry Pi Pico LED test](path/to/image.png) -->

## 4. Challenges and Solutions

One of the main challenges was configuring CMake for the Raspberry Pi Pico development environment. Another challenge was understanding how to upload programs using the BOOTSEL button and connect the Pico in bootloader mode. These issues were addressed by reviewing the setup process and testing different programming and upload methods.

## 5. Individual Contributions

- **Laith:** Set up the development environments, configured the Raspberry Pi Pico, and implemented and tested the LED blinking program.

## 6. Next Steps

Week 2 will focus on exploring the I²S audio interface and learning how to configure and use the Raspberry Pi Pico's Programmable Input/Output (PIO) state machines. The goal is to understand how these features can be implemented and integrated into the project.
