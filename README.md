# Synchronous-Arduino-Interconnect
Electronics Club Project

## Overview
This repository contains the firmware for a custom synchronous communication system built for Arduino microcontrollers. It implements two distinct communication protocols from scratch without relying on built-in hardware UART/SPI/I2C peripherals:
1. **Clocked Morse Code Communication:** A unique implementation where traditional Morse code elements (dits and dahs) are transmitted over a data line, synchronized by a master clock signal.
2. **Synchronous Serial Communication:** A custom bit-banging serial protocol that shifts 8-bit characters over a data line alongside a clock line.

## Protocol Evolution: Fixed vs. Variable Length Data
This project was built to explore the challenges of hardware-level data transmission by transitioning from a rigid, fixed-length serial link to a dynamic, variable-length protocol.

### 1. The Baseline: Fixed-Length Serial
In the standard synchronous serial implementation (`Serial_Communication`), communication relies on strict predictability. Both the transmitter and receiver agree in advance that exactly 8 bits constitute a single data frame (standard ASCII). The receiver simply counts 8 clock pulses, processes the byte, and resets.

### 2. The Challenge: Variable-Length Morse Code
The clocked Morse protocol introduces a significant logic challenge: the data payload is no longer a fixed length. For example, the character 'E' (Dit) requires a short 4-bit sequence (`1000`), while 'J' (Dit-Dah-Dah-Dah) requires a massive 16-bit sequence (`1011101110111000`). Because the bit-length fluctuates wildly, the receiver cannot rely on a simple bit-counter to know when a character or word is complete.

### 3. The Solution: Structural Delimiters
To solve the problem of continuous, variable-length bit streams, this custom protocol utilizes time-based delimiters to signal boundaries. Instead of counting data bits, the receiver counts consecutive clock cycles where the data line remains LOW (`zero_count`):
* **Character Boundary (Pause):** 3 consecutive zeros indicate the end of a single Morse character.
* **Word Boundary (Space):** 7 consecutive zeros indicate the end of a full word. 

By actively monitoring for these specific delimiter sequences, the system successfully bridges the gap between basic physical-layer pin toggling and advanced data-link framing, enabling the reliable transport of unpredictable data payloads.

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
