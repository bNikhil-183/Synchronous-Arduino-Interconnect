# Synchronous-Arduino-Interconnect
Electronics Club Project

## Overview
This repository contains the firmware for a custom synchronous communication system built for Arduino microcontrollers. It implements two distinct communication protocols from scratch without relying on built-in hardware UART/SPI/I2C peripherals:
1. **Clocked Morse Code Communication:** A unique implementation where traditional Morse code elements (dits and dahs) are transmitted over a data line, synchronized by a master clock signal.
2. **Synchronous Serial Communication:** A custom bit-banging serial protocol that shifts 8-bit characters over a data line alongside a clock line.

## Hardware Requirements
* 2x Arduino Uno (or compatible microcontrollers)
* 2x 16x2 LCD Displays (Standard Hitachi HD44780 compatible)
* Jumper wires
* 10k Potentiometers (for LCD contrast)

## Pin Configuration
**LCD Wiring (Both Transmitter and Receiver):**
* RS -> Pin 12
* EN -> Pin 11
* D4 -> Pin 5
* D5 -> Pin 4
* D6 -> Pin 3
* D7 -> Pin 9

**Communication Lines:**
* `CLOCK_PIN` -> Pin 2 (Requires interrupt capability on the receiver)
* `TX_PIN` / `RX_PIN` -> Pin 7

## Project Structure
* `Morse_Clocked_Transmitter.ino`: Translates an alphanumeric string into Morse code and transmits it synchronously.
* `Morse_Clocked_Reciever.ino`: Receives the clocked Morse signal, decodes it using a hash table, and displays the alphanumeric characters.
* `Serial_Communication_Transmitter.ino`: Transmits ASCII characters bit-by-bit using a custom clock and data line protocol.
* `Serial_Communication_Reciever.ino`: Reads the incoming bits on the rising edge of the clock interrupt and reconstructs the ASCII characters.

## Protocol Details
### 1. Synchronous Serial Protocol
* **Baud Rate:** Configurable via the `CLOCK` macro (default 500 bits per second).
* **Data Transmission:** MSB (Most Significant Bit) first.
* **Synchronization:** The receiver uses an external interrupt (`RISING` edge) on Pin 2 to sample the data line (`RX_PIN`).

### 2. Clocked Morse Protocol
Instead of relying purely on asynchronous timing gaps, this system uses a clock signal to define the duration of Morse elements:
* **DIT:** 1 clock cycle high.
* **DAH:** 3 clock cycles high.
* **RECESS:** 1 clock cycle pause between elements of the same letter.
* **PAUSE:** 3 clock cycles pause between different letters.
* **SPACE:** 7 clock cycles pause between different words.

## Usage
1. Flash the transmitter firmware to one Arduino and the receiver firmware to the other.
2. Connect Pin 2 (Clock) of the transmitter to Pin 2 of the receiver.
3. Connect Pin 7 (Data) of the transmitter to Pin 7 of the receiver.
4. **Important:** Ensure the GND (Ground) pins of both Arduinos are connected together.
5. Power both boards. The transmitter will automatically begin sending the hardcoded message, and the receiver will decode and display it on the LCD.
