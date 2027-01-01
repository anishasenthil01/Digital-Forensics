# Audio Steganography – LSB Analysis

## Objective
To understand audio steganography and embed/extract a secret message using Least Significant Bit (LSB) manipulation in a WAV file.

## Tools Used
- SoX
- Python 3
- Python wave module
- Ubuntu Linux

## 1. Audio Creation
Generated a 5-second, 440 Hz sine-wave audio file.

Command:
```bash
sox -n -r 44100 -c 1 sample.wav synth 5 sine 440
