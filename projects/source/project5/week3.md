**ELIC 329 · Advanced Digital & Embedded Systems**  
Project 5 - Weekly Progress

[Week 1](./week1.md) | [Week 2](./week2.md) | [Week 3](./week3.md) | [Week 4](./week4.md)

# Week 3 - Speaker Integration and Audio Playback

## 1. Introduction

This week focused on integrating the speaker into the circuit and getting audio playback working with the Raspberry Pi Pico. Our main goal was to successfully reproduce the audio captured by the microphone through the speaker.

## 2. Design Summary

We connected the speaker to the circuit and configured the Raspberry Pi Pico to process the microphone audio data and send it to the speaker. This allowed us to establish an audio path from the microphone input to the speaker output.

## 3. Testing and Results

We successfully got the speaker to play the audio captured by the microphone. This confirmed that both the microphone input and speaker output were working together, allowing the system to capture and reproduce audio through the circuit.

<!-- Add image: ![Speaker audio playback testing](path/to/image.png) -->

## 4. Challenges and Solutions

One of the main challenges was configuring the speaker output and ensuring that the audio data from the microphone was correctly transferred for playback. We addressed this by testing the audio input and output separately before integrating them into one system.

## 5. Individual Contributions

- **Our Team:** Integrated the speaker into the circuit, configured audio playback, and successfully reproduced the audio captured by the microphone.

## 6. Next Steps

Week 4 will focus on developing and implementing audio filters and effects, starting with a reverb effect. Our goal is to process the microphone audio before sending it to the speaker, allowing us to modify the sound and introduce the reverb effect during playback.

## 7. Code Implementation

The following MicroPython code configures the Raspberry Pi Pico to receive audio samples from the microphone using the I²S interface. The samples are stored in a buffer and played back to the speaker.

```python
import machine
import micropython
import array
from machine import I2S

SAMPLE_RATE = 16000
BITS = 32
N = 256           # samples per buffer
GAIN_SHIFT = 3        # mic boost: each +1 doubles volume (0-7)

led = machine.Pin("LED", machine.Pin.OUT)

mic = I2S(
  0,
  sck=machine.Pin(14),
  ws=machine.Pin(15),   # must be SCK + 1 on RP2
  sd=machine.Pin(10),
  mode=I2S.RX,
  bits=BITS,
  format=I2S.MONO,
  rate=SAMPLE_RATE,
  ibuf=8192
)

spk = I2S(
  1,
  sck=machine.Pin(11),   # BCLK
  ws=machine.Pin(12),   # LRC (must be SCK + 1 on RP2)
  sd=machine.Pin(13),   # DIN
  mode=I2S.TX,
  bits=BITS,
  format=I2S.MONO,
  rate=SAMPLE_RATE,
  ibuf=8192
)

@micropython.native
def amplify(buf, n, shift):
  # Boost 24-bit samples and clip instead of wrapping around
  for i in range(n):
    s = (buf[i] >> 8) << shift
    if s > 8388607:
      s = 8388607
    elif s < -8388608:
      s = -8388608
    buf[i] = s << 8

buf = array.array('i', [0] * N)  # 32-bit signed samples
mv = memoryview(buf)
count = 0

print("Mic -> speaker running. Ctrl+C to stop")

try:
  while True:
    n = mic.readinto(buf)
    if n > 0:
      amplify(buf, n // 4, GAIN_SHIFT)
      spk.write(mv[:n // 4])
      
      count += 1
      if count % 50 == 0:
        led.toggle()


except KeyboardInterrupt:
  print("Stopped")

finally:
  led.off()
  mic.deinit()
  spk.deinit()
```
