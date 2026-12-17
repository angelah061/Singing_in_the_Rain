# Singing in the Rain - CICS 256 Group Project

Project Website: [View Our Google Site](https://sites.google.com/umass.edu/singingintherain?usp=sharing)

## Overview

Singing in the Rain is a pitch-controlled arcade game built for CICS 256 (Make: A Hands-on Introduction to Physical Computing). The player will sing into a microphone to steer an umbrella and shield themselves from incoming raindrops.

The game is displayed on a 16x16 NeoPixel LED matrix, where a red bar at the bottom represents your umbrella and falling blue columns act as raindrops. Because the umbrella's horizontal position is mapped directly to your vocal pitch, you have to hit the right notes at the right time to block every drop!

## Repository Structure

- SIR_Arduino/ - Arduino code for ESP32 microcontroller, including real-time microphone audio sampling, YIN pitch detection, and 16x16 LED matrix game logic.
- SIR_Processing/ - Processing sketch for capturing vocal pitch via a laptop microphone, displaying the detected frequency/note, and sending pitch data over serial communication (requires a separate Arduino sketch to drive the LED matrix).

## Hardware

- Microcontroller: ESP32
- Sensors & Display: Microphone Module, 16x16 NeoPixel LED Matrix

## Contributors
- Angela Hu - Microphone sensor integration, YIN pitch detection, and game/audio code merge
- Paige Manapat - 16x16 NeoPixel matrix game logic, level progression, and scoring system
- Tony Nguyen - Hardware assembly/soldering and physical prototyping
