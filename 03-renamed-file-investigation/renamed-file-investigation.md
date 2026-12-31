# FI-03 – Renamed File Investigation

## Objective
To investigate a file with a misleading extension and identify its actual format.

## Tools Used
- file
- xxd
- sha256sum
- Linux terminal

## Evidence
- original.txt
- suspicious.jpg

## Investigation Steps

### 1. File Type Identification
Command:
`file original.txt suspicious.jpg`

### 2. Hexadecimal Analysis
Command:
`xxd -l 32 original.txt`
`xxd -l 32 suspicious.jpg`

Both files showed identical initial bytes.

### 3. MIME Type Analysis
Command:
`file --mime original.txt suspicious.jpg`

Finding: Both files were identified as `text/plain; charset=us-ascii`.

### 4. SHA-256 Hash Comparison
Both files produced the same SHA-256 hash:

`8be1e1839f61dfea62e2e55c4f3fc9fb4d4da0f30802d8599172f3f54c5925d4`

### 5. JPEG Signature Verification
Command:
`xxd -l 8 suspicious.jpg`

Finding: The file did not contain the JPEG starting signature `FF D8 FF`.

## Final Findings
- The `.jpg` extension did not represent the actual file format.
- MIME detection identified both files as plain text.
- Both files had identical SHA-256 hashes.
- The suspicious file was a renamed copy of the original text file.

## Conclusion
Successfully identified a file extension mismatch using file identification, hexadecimal inspection, MIME type detection, and hash comparison.
