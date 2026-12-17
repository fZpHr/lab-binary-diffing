# Patch diffing CVE-2023-42366 (BusyBox)

Recovering a vulnerability from its fix, on a **stripped ARM binary**, with no source
code — the way you would on a real firmware.

The target is **CVE-2023-42366**, a one-byte heap buffer overflow in the `next_token`
function of BusyBox's `awk` interpreter.

## Idea

Patch diffing means comparing a binary **before** and **after** a security fix to
isolate the one function that changed, then understanding the bug from that change.

Here, both versions of BusyBox are cross-compiled for ARM:

- **vulnerable** = the commit just before the fix;
- **patched** = the fix commit;

then stripped (like a firmware), and compared with Ghidra through `ghidriff`.

## Finding the fix commit

BusyBox commits rarely cite the CVE number, so grepping for "CVE-2023-42366" returns
nothing. The CVE description points at the `next_token` function in `awk`, so search
the log by the applet and the bug type instead:

```bash
git clone https://git.busybox.net/busybox
cd busybox
git log --all --oneline -i --grep="awk" | grep -i -E "overflow|next_token"
```

```
15666f3e9 awk: fix 1-byte heap-buffer-overflow in next_token() string parse
e2e380298 awk: fix printf buffer overflow
4f27503a1 awk: get rid of "move name one char back" trick in next_token()
832cb4fcb awk: make ltclass ("last token class") local to next_token()
8c5da0323 awk: more efficient -f FILE, document what "some trick in next_token" is
```

The first line is the fix: `15666f3e9`. Its parent (`15666f3e9^`) is the last
vulnerable revision.

## Building the two binaries

```bash
mkdir -p bins

# --- VULNERABLE version (parent of the fix) ---
git checkout -f 15666f3e9^
make distclean
make defconfig
# Disable applets that no longer build with a recent toolchain
sed -i 's/CONFIG_WERROR=y/# CONFIG_WERROR is not set/' .config   # warnings as non-fatal
sed -i 's/CONFIG_TC=y/# CONFIG_TC is not set/' .config           # tc.c: removed kernel structs
make -j"$(nproc)" CROSS_COMPILE=arm-linux-gnueabi- busybox
arm-linux-gnueabi-strip busybox
cp busybox ../bins/busybox_vuln

# --- PATCHED version (the fix) ---
git checkout -f 15666f3e9
make distclean
make defconfig
sed -i 's/CONFIG_WERROR=y/# CONFIG_WERROR is not set/' .config
sed -i 's/CONFIG_TC=y/# CONFIG_TC is not set/' .config
make -j"$(nproc)" CROSS_COMPILE=arm-linux-gnueabi- busybox
arm-linux-gnueabi-strip busybox # strip symbols, like a real firmware
cp busybox ../bins/busybox_patched

cd ..
```

## Diff

```bash
ghidriff bins/busybox_vuln bins/busybox_patched
```


Output in `ghidriffs/`:

- `busybox_vuln-busybox_patched.ghidriff.md` — the report (modified functions)
- `json/…` — the same data as JSON

Out of ~8000 functions, exactly one has a real code change
(`matched_funcs_with_code_changes: 1`).

## Results

**Modified function: `FUN_000df770` = `next_token`** (the awk lexer).

It is identified without its name (stripped binary) by:

- the handling of `#` (0x23, comment), `/` (0x2f, regex), `"` (0x22, string) and
  numbers;
- the error strings "Unexpected token" and "Unexpected end of string".

**The fix**, inside the loop that reads a double-quoted string:

```diff
-  while (bVar2 = *pbVar3, bVar2 != 0x22) {
-    if (bVar2 == 10 || bVar2 == 0) goto LAB_2;
-    local_30 = pbVar3;
-    bVar2 = FUN_000def0c(&local_30);   // decodes the \x escape
-    *pbVar11 = bVar2;
-    pbVar3 = local_30;
-    pbVar11 = pbVar11 + 1;
+  while (*pbVar11 != 0x22) {
+    if (*pbVar11 == 10) goto LAB_2;
+    local_30 = pbVar11;
+    iVar7 = FUN_000def0c(&local_30);
+    *pbVar3 = (byte)iVar7;
+    if (iVar7 == 0) goto LAB_2;        // <-- added check
+    pbVar3 = pbVar3 + 1;
+    pbVar11 = local_30;
```
Clean version:

```diff
- while ((c = *src) != '"') {
-   if (c == '\n' || c == '\0')   
-       goto error;
-   c = unescape(&src);           // decodes the \x escape
-  *dst = c;
-   dst++;
-  *dst = '\0';
+  while (*src != '"') {
+     if (*src == '\n')
+         goto error;
+    c = unescape(&src);
+    *dst = c;
+    if (c == '\0')
+         goto error;       // <-- added check
+    dst++;
+    *dst = '\0';
```

**The vulnerability:** if a double-quoted string ends with a backslash right before
the end of input (with no closing quote), the escape decoder (`FUN_000def0c`) consumes
the backslash and the trailing NUL byte. The old loop failed to detect this premature
end and wrote **one byte past the buffer**.

**The fix** separates the read pointer (`pbVar11`) from the write pointer (`pbVar3`)
and adds `if (iVar7 == 0) goto LAB_2;`: as soon as decoding reaches the end of the
string, it stops with "Unexpected end of string". The one-byte overflow is gone.

## Note: telling the patch apart from the noise

The report also lists "Deleted" (4) and "Added" (1) functions. These are not real
additions or deletions. The fix grew `next_token` by 8 bytes (1192 → 1200), which
**shifted every following function in memory**; `ghidriff` could not match a few of
them by exact bytes and reports them as added/deleted. They are unrelated applets
(`getfattr`, `uniq`, `tty`…). Only the `code changes: 1` counter points to the real
fix.

## Tools

- **BusyBox** — the reference embedded userland (a realistic target).
- **gcc-arm-linux-gnueabi** — 32-bit ARM cross-compilation.
- **Ghidra 12.2** — disassembler / decompiler (requires JDK 25).
- **ghidriff** — a Python patch-diffing engine built on Ghidra, no license needed.