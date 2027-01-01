# Image Steganography Investigation

## Objective
To hide and recover a text file inside a JPEG image using Steghide.

## Tools Used
- Ubuntu Linux
- Steghide 0.5.1
- ImageMagick
- SHA-256

## Lab Setup
- Cover image: cover.jpg
- Hidden file: secret.txt
- Image resolution: 400x300
- Hidden message: This is my first hidden forensic message.

## Procedure

### 1. Create Cover Image
Created a 400x300 JPEG image using ImageMagick.

### 2. Create Secret File
Created a text file containing a sample forensic message.

### 3. Embed Secret Data
Command:
`steghide embed -cf cover.jpg -ef secret.txt`

The secret file was embedded inside the JPEG using a passphrase.

### 4. Inspect Embedded Data
Command:
`steghide info cover.jpg`

Findings:
- Embedded file: secret.txt
- Size: 42 bytes
- Encryption: Rijndael-128 CBC
- Compression: Enabled

### 5. Extract Hidden Data
Command:
`steghide extract -sf cover.jpg`

The hidden file was successfully recovered.

### 6. Verify Evidence
Calculated the SHA-256 hash of the recovered file.

## Conclusion
Successfully embedded and recovered a hidden text file from a JPEG image using Steghide.

This practical demonstrated image steganography, hidden-data inspection and extraction.
