# Embedded Files and File Carving

## 1. Objective
To understand how hidden files can be embedded inside another file and how file carving tools can recover files from raw data.

## 2. Tools Used
- Binwalk
- Foremost
- ExifTool
- Linux terminal
- SHA-256

## 3. Embedded File Investigation

Created a JPEG image (`base.jpg`) and a ZIP archive containing `secret.txt`.

Appended the ZIP archive to the JPEG:

```bash
cat base.jpg hidden.txt > evidence.jpg
```

Identified the file:

```bash
file evidence.jpg
```

The output identified the outer file as JPEG.

## 4. Embedded File Detection Using Binwalk

Command:

```bash
binwalk evidence.jpg
```

Results:

| Decimal Offset | Hex Offset | Detection |
|---:|---|---|
| 0 | 0x0 | JPEG image |
| 1712 | 0x6B0 | ZIP archive |
| 1897 | 0x769 | ZIP ending record |

Binwalk successfully detected the ZIP archive appended to the JPEG.

## 5. Embedded File Extraction

Command:

```bash
binwalk -e evidence.jpg
```

Recovered files:
- `6B0.zip`
- `secret.txt`

Verified the recovered message:

```text
this is the hidden forensic evidence.
```

Compared original and recovered file hashes:

```bash
sha256sum secret.txt _evidence.jpg.extracted/secret.txt
```

Both SHA-256 hashes matched.

## 6. File Carving Using Foremost

Created a raw evidence file:

```bash
cat base.jpg > raw-evidence.bin
```

Performed JPEG file carving:

```bash
foremost -t jpg -i raw-evidence.bin -o carved-output
```

Recovered file:

```text
carved-output/jpg/00000000.jpg
```

Verified the recovered file type using `file`.

Compared original and recovered JPEG hashes:

```bash
sha256sum base.jpg carved-output/jpg/00000000.jpg
```

Both hashes matched:

```text
2923f6f7b33538ea6e6b4d49f9844920a5be56e06809b8005b5f24c930a95135
```

## 7. Key Learnings

- File extensions do not guarantee actual file formats.
- Binwalk detects embedded files using signatures.
- Binwalk can extract recognised embedded files.
- Foremost performs file carving using file signatures and format-specific rules.
- SHA-256 helps verify recovered evidence integrity.
- File identification alone cannot prove that a file contains no additional hidden data.

## 8. Conclusion

Successfully detected and extracted an embedded ZIP archive from a JPEG image using Binwalk. Also recovered a JPEG from raw evidence using Foremost and verified both recovered files using SHA-256 hash comparison.

This practical demonstrated embedded-file analysis, file carving, and evidence integrity verification.
