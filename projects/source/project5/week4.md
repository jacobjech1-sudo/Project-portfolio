**ELIC 329 · Advanced Digital & Embedded Systems**  
Project 5 - Weekly Progress

[Week 1](./week1.md) | [Week 2](./week2.md) | [Week 3](./week3.md) | [Week 4](./week4.md)

# Week 4 - Audio Filtering and Reverb

## 1. Introduction

This week focused on implementing a reverb effect into the audio system using the Raspberry Pi Pico.

## 2. Design Summary

We implemented a digital reverb effect to process the microphone audio before sending it to the speaker. This added delayed reflections to the original audio.

This was done by first running the samples through 4 parallel comb filters with varying delays
After this they are run through 2 consecutive allpass filters 

Together the comb filters add delay and the all-pass filters which combines the echo in one nice smooth sounding reverb.

Due to issues that are mentioned in Challenges and Solutions we used a premade melody to test and demonstrate the reverb effect. 

```G4, A4, C5, D5, E5, G5, R = 392, 440, 523, 587, 659, 784, 0

MELODY = [(E5, 1), (G5, 1), (C5, 2), (R, 2), (D5, 1), (E5, 1), (G4, 2), (R, 2), (A4, 1), (C5, 1), (E5, 1), (D5, 1), (C5, 2), (R, 2), (G4, 4), (R, 17)]

```
To make the melody we begin by defining the frequencies for the notes we will use + R which is defined to have a frequency of 0Hz. 

Next the melody is constructed into a list of (frequency/note , amount of beats)

Finally the melody is passed to a function build_song, which has some hardcoded parameters such as the number of samples per second. The length of a beat is 150ms

After this a song array is constructed with a length of ```sum(b for _, b in melody) * beat * rate // 1000 * 2```

This is the total number of beats, converted to milliseconds, then to samples, then multiplied by 2 because each sample takes 2 bytes.

The song array packed using the function below

```struct.pack_into("<h", song, k, x)```

This packs the sample x as a signed 16bit int in little endian byte order (LSByte first) at byte position k. After each sample k is incremented by 2 to move to the next free slot


## 3. Testing and Results

We successfully implemented and tested the reverb effect. The speaker was able to reproduce the microphone audio with the added reverb effect, With some issues to be mentioned later in the challenges and solutions section




https://github.com/user-attachments/assets/b90e65d4-cf9b-4f73-a7ba-14468bfba4cb

In this video it first plays the regular melody, then plays the melody with reverb. There is a significant delay as its quite intensive to add reverb.

## 4. Challenges and Solutions

We worked on adjusting the audio processing to achieve the desired reverb effect while maintaining continuous audio playback.

We had consistent issues with our microphone so decided for demonstration purposes we hard coded an audio melody in and ran that through the reverb effect. 

The issue we mainly faced was that the pico was simply not powerful enough to proccess the audio live, or even delayed.  its quality would have to be significantly reduced to make it live, at which point it cant even really be determined whether or not reverb has been added

Noise and feedback were also significant issues but due to the weakness of the pico we decided to just use a hardcoded melody for the reverb demonstration.



## 5. Individual Contributions

- **Our Team:** Implemented and tested the digital reverb effect and integrated it into the microphone-to-speaker audio system.

## 6. Next Steps

We will continue testing and refining the audio processing to improve the overall sound quality and system performance.

We would also like to get the microphone working properly so that we can demonstrate that reverb is working effectively. This would most likely involve having to use a more powerful board like a ESP32-S3 which has a lot more ram and a much fast dual core proccessor

## 7. Code Implementation

The following MicroPython code implements the reverb effect on a simple melody before playing it through the speaker.

```python
import struct, array

from machine import I2S, Pin


RATE = 8000

VOL = 4000

BEAT = 150 # ms per beat

BITS = 32


mic = I2S(0, sck=machine.Pin(14), ws=machine.Pin(15), sd=machine.Pin(10), mode=I2S.RX, bits=BITS, format=I2S.MONO, rate=RATE, ibuf=8192)

spk = I2S(1, sck=Pin(11), ws=Pin(12), sd=Pin(13), mode=I2S.TX, bits=16, format=I2S.MONO, rate=RATE, ibuf=8192)


G4, A4, C5, D5, E5, G5, R = 392, 440, 523, 587, 659, 784, 0

MELODY = [(E5, 1), (G5, 1), (C5, 2), (R, 2), (D5, 1), (E5, 1), (G4, 2), (R, 2), (A4, 1), (C5, 1), (E5, 1), (D5, 1), (C5, 2), (R, 2), (G4, 4), (R, 17)]


def build_song(melody, beat=150, rate=8000, vol=4000):

 song = bytearray(sum(b for _, b in melody) * beat * rate // 1000 * 2)

 k = 0


 for note, beats in melody:

  n = beats * beat * rate // 1000

  for j in range(n):

   x = (vol if (j * note) % rate < rate // 2 else -vol) if note and j < n // 2 else 0

   struct.pack_into("<h", song, k, x)

   k += 2

 return song


combs = [[0] * n for n in (237, 296, 329, 349)]

allpasses = [[0] * n for n in (40, 13)]

count = 0


def reverb(x):

 global count


 def comb(buf):

  i = count % len(buf)  # where we are in the delay

  old = buf[i]

  buf[i] = x + old * 3 // 4 # feed 75% back in

  return old


 def allpass(buf, s):

  i = count % len(buf)

  old = buf[i]

  out = old - s // 2

  buf[i] = s + out // 2

  return out


 wet = sum(comb(b) for b in combs) // 4 # 4 combs, averaged


 for b in allpasses:      # then 2 allpasses

  wet = allpass(b, wet)

 count += 1

 return max(-32767, min(32767, x + wet))


def add_effect(song, effect):

 for k in range(0, len(song), 2):

  x = struct.unpack_from("<h", song, k)[0] # read a sample

  struct.pack_into("<h", song, k, effect(x)) # write it back changed

 return song


print("Rendering...")


N = 256

buf = array.array('i', [0] * N)

mv = memoryview(buf)

count = 0


while True:

 song = build_song(MELODY)

 spk.write(song)


 print("REVERB")


 effect = add_effect(song, reverb)

 spk.write(effect)
```
