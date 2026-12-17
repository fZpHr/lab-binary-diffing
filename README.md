# lab-binary-diffing

Patch diffing practice on BusyBox: rebuild a binary before and after a security fix,
strip it (like a real firmware), and find the fix on the stripped ARM binary with
Ghidra + ghidriff.

- **busybox-1** — CVE chosen by Claude for training purposes. Learning how patch
  diffing works, step by step. (awk, CVE-2023-42366, a heap overflow)
  → [busybox-1/README.md](busybox-1/README.md)

- **busybox-2** — I picked the latest BusyBox CVE myself, understood it, and redid the
  whole ghidriff binary-diff workflow on my own. (tftpd, CVE-2026-136411, a path
  traversal) → [busybox-2/README.md](busybox-2/README.md)

## Tools

- gcc-arm-linux-gnueabi — ARM cross-compilation
- Ghidra 12.2 (JDK 25)
- ghidriff — Python patch-diffing engine on top of Ghidra