# File Recovery Fundamentals

## Objective
To understand deleted file recovery using an ext4 filesystem image and inode analysis.

## Tools Used
- Ubuntu WSL
- debugfs
- e2fsck
- SHA-256

## Practical Steps

1. Created a 20 MiB disk image using `dd`.
2. Formatted the image with an ext4 filesystem using `mkfs.ext4`.
3. Inspected filesystem information using `debugfs`.
4. Created a test file inside the image using `debugfs -w`.
5. Removed its directory entry using `unlink`.
6. Used `e2fsck -fn` to identify an unattached inode.
7. Extracted inode 12 using the `debugfs dump` command.
8. Verified the recovered file content and SHA-256 hash.

## Recovery Evidence

**Original content:**
`LAPTOP-COAHDCT5`

**Recovered content:**
`LAPTOP-COAHDCT5`

**SHA-256:**
`364482e5143cf5c91867699e83f584623d45e7c73749f20f845e0dc83f046a96`

The original source and recovered file hashes matched.

## Key Learnings

- Understanding inode structures.
- Difference between directory entry deletion and data removal.
- Identifying unattached inodes.
- Using debugfs to inspect and extract file data.
- Using SHA-256 to verify recovered file integrity.

## Conclusion

Successfully recovered a deleted test file from a controlled ext4 filesystem image. The recovered content and SHA-256 hash matched the original source.

**Note:** Recovery was performed on a disposable disk image, not the actual system filesystem.
