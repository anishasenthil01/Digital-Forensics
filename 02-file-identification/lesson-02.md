# Lab 02 – File Identification and Analysis

## Objective
To identify file types, inspect metadata, analyse hexadecimal data, and detect file extension mismatches.

## Tools Used
- Ubuntu
- file
- stat
- xxd
- strings
- ls

## Practical Exercises

1. Created a sample text evidence file.
2. Identified its file type using `file`.
3. Inspected metadata using `stat`.
4. Examined raw bytes using `xxd`.
5. Analysed the first 16 bytes.
6. Studied PDF magic bytes: 25 50 44 46.
7. Extracted readable strings using `strings`.
8. Tested a file extension mismatch using suspicious.jpg.

## Key Findings

- File extensions do not guarantee actual file formats.
- Magic bytes help identify file formats.
- Hexadecimal representation shows raw file bytes.
- Metadata provides information about files.
- Strings extracts readable text from files.

## Conclusion
Learned basic file identification and analysis techniques used in digital forensics.
