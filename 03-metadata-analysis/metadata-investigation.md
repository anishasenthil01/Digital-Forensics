# Metadata Analysis – EXIF, IPTC, XMP & GPS Investigation

## Objective
To examine image metadata using ExifTool and identify camera information, timestamps, GPS coordinates and other embedded metadata.

## Tools Used
- ExifTool 12.76
- Ubuntu WSL
- Linux terminal

## 1. EXIF Metadata Analysis

Created a test image copy and added sample metadata.

```bash
exiftool -Make="Canon" -Model="EOS R5" -DateTimeOriginal="2026:12:25 10:30:00" exif-lab.jpg
