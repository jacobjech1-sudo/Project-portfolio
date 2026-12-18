**ELIC 329 · Advanced Digital & Embedded Systems**  
Project 5 - Weekly Progress

[Week 1](./week1.md) | [Week 2](./week2.md) | [Week 3](./week3.md) | [Week 4](./week4.md)

# Week 2 - Microphone Input and Audio Data

## 1. Introduction

This week focused on assembling the microphone circuit and testing audio input using the Raspberry Pi Pico. Our main goal was to successfully read audio data from the microphone and display the captured data through the serial terminal.

## 2. Design Summary

We soldered the microphone components onto the circuit board and connected them to the Raspberry Pi Pico. We then configured the microphone interface to capture audio signals, allowing the microcontroller to receive the incoming data.

## 3. Testing and Results

After soldering and assembling the components, we successfully tested the microphone. The Raspberry Pi Pico was able to read the incoming microphone data and display the received audio samples in the serial terminal. This confirmed that the microphone circuit and data communication were working correctly.

<!-- Add image: ![Microphone audio data displayed in serial terminal](path/to/image.png) -->

## 4. Challenges and Solutions

One of the main challenges was assembling and soldering the microphone components and ensuring the connections were correct. We had some mix ups with the microphones I2S pins. 

We also had to configure the communication interface and verify that the received audio samples were being displayed correctly.  It did prove hard to trouble-shoot as the samples we were seeing were just raw values, we couldn't tell whether they were correct or not. These issues were addressed through circuit testing and adjustments to the program.


## 5. Individual Contributions

- **Laith** configured the Raspberry Pi Pico to read microphone data, and successfully displayed the received audio samples in the serial terminal.
  
- **jacob** Soldered and assembled the microphone circuit

## 6. Next Steps

Week 3 will focus on integrating the speaker into the circuit. Our goal is to take the audio captured by the microphone and play it through the speaker, allowing the system to reproduce the captured audio in real time.

## 7. Code Implementation

The following MicroPython code configures the Raspberry Pi Pico to receive audio samples from the microphone using the I²S interface. The samples are stored in a buffer and displayed in the serial terminal.

```python
import machine
from machine import I2S
import array

SAMPLE_RATE = 16000
BITS = 32
N = 256

mic = I2S(
    0,
    sck=machine.Pin(14),
    ws=machine.Pin(15),
    sd=machine.Pin(10),
    mode=I2S.RX,
    bits=BITS,
    format=I2S.MONO,
    rate=SAMPLE_RATE,
    ibuf=8192
)

buf = array.array('i', [0] * N)

print("Microphone input running. Ctrl+C to stop")

try:
    while True:
        n = mic.readinto(buf)

        if n > 0:
            for i in range(n // 4):
                print(buf[i])

except KeyboardInterrupt:
    print("Stopped")

finally:
    mic.deinit()
```

