# Video Steganography Investigation

## Objective
To understand video steganography by embedding a secret message into video frame pixel data using Least Significant Bit (LSB) encoding.

## Tools Used
- FFmpeg
- FFprobe
- Python 3
- Pillow (PIL)
- Linux

## Lab Process

### 1. Video Analysis
- Created a sample 5-second video using FFmpeg.
- Analysed codec, resolution, frame rate and duration using FFprobe.
- Extracted 125 frames from the video.

### 2. Frame Analysis
- Inspected extracted PNG frames using `file`, `strings`, `xxd` and `binwalk`.
- Generated a lossless FFV1 video to preserve pixel values during the experiment.

### 3. Secret Message Embedding
- Used Python and Pillow to embed the message `VIDEO FORENSICS SECRET` into the Red channel's Least Significant Bits of the first frame.
- Stored the message length in a 4-byte header.

### 4. Video Reconstruction
- Reconstructed the video from the modified frames using FFmpeg and FFV1.
- Extracted frames from the reconstructed video for verification.

### 5. Message Extraction
- Used a Python extraction script to read the Red-channel LSBs.
- Successfully recovered the original message from the reconstructed video.

## Result

**Recovered Message:** `VIDEO FORENSICS SECRET`

The message was successfully extracted after video reconstruction.

## Key Learnings
- Video files contain individual frames that can be analysed independently.
- LSB steganography can hide information inside pixel values.
- Lossless codecs such as FFV1 preserve modified pixel values.
- Lossy compression may alter LSB
