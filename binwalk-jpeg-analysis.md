# JPEG Structure and Binwalk Analysis

## Objective
To inspect a JPEG file's structure and identify embedded file signatures.

## Tools Used
- Binwalk
- xxd
- stat
- strings
- ExifTool

## Practical Analysis

### 1. Binwalk Scan

Command:
`binwalk test-image.jpg`

Finding:
- JPEG image data detected at decimal offset 0.
- JFIF standard 1.01 identified.
- No additional recognised file signatures reported.

### 2. Hexadecimal Inspection

Command:
`xxd -s -32 test-image.jpg`

Finding:
- JPEG End of Image marker (FF D9) found at the end.

### 3. File Size Verification

Command:
`stat -c '%s bytes' test-image.jpg`

Output:
1712 bytes.

### 4. Strings Analysis

Command:
`strings test-image.jpg`

Finding:
- JFIF was identified as a readable string.
- No obvious readable hidden message was found.

## Key Learnings

- Binwalk identifies recognised file signatures and structures.
- FF D9 represents the JPEG End of Image marker.
- Hexadecimal offsets help locate bytes inside a file.
- A clean Binwalk scan does not prove that hidden data is absent.

## Conclusion

Performed basic JPEG structure inspection using Binwalk,
hexadecimal analysis, strings, and file-size verification.
