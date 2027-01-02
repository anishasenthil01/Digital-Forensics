# Advanced Steganography – Layered Archive Investigation

## Objective
To investigate a file containing multiple data layers and recover an embedded archive using digital forensic tools.

## Tools Used
- Binwalk
- ExifTool
- xxd
- SHA-256
- Linux commands

## Lab Process

### 1. Evidence Preparation
- Created a PNG cover image.
- Created a text file containing a secret message.
- Compressed the secret file into a ZIP archive.
- Appended the ZIP archive to the PNG image to create `suspicious_image.png`.

### 2. Embedded Data Detection
- Used `file` to identify the visible PNG file type.
- Used Binwalk to detect the appended ZIP archive.
- Identified the ZIP archive starting at decimal offset 199 (`0xC7`).

### 3. Archive Extraction
- Used `binwalk -e suspicious_image.png`.
- Recovered the ZIP archive and `archive_secret.txt`.

### 4. Metadata and Structure Analysis
- Used ExifTool to identify trailer data after the PNG IEND chunk.
- Used `xxd` to inspect the final bytes.
- Observed ZIP Central Directory (`50 4B 01 02`) and End of Central
