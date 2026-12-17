# CVE-2026-136411 — BusyBox tftpd absolute path traversal

Published Nov 24, 2026 · CVSS 4.0 9.3 Critical
https://app.opencve.io/cve/CVE-2026-136411

Fix commit:
https://github.com/mirror/busybox/commit/b67f7b7d14ac98ca84491718d364b955d21a9cd5

Found on OpenCVE (BusyBox vendor page). The CVE page links directly to the fix commit
on `github.com/mirror/busybox`.

## Understanding the CVE

```
git show b67f7b7d14ac98ca84491718d364b955d21a9cd5
```

```diff
@@ -911,7 +911,15 @@ int tftpd_main(int argc UNUSED_PARAM, char **argv)
        if (argv[0]) {
-               xchroot(argv[0]);
+               const char *DIR = argv[0];
+               if (chroot(DIR) == 0)
+                       DIR = "/";
+               /*
+                * If chroot failed, assume that we aren't root,
+                * and at least chdir to the specified DIR.
+                * If chroot worked, move current dir to new "/":
+                */
+               xchdir(DIR);
        }
@@ -939,12 +947,21 @@ int tftpd_main(int argc UNUSED_PARAM, char **argv)
        local_file = G.block_buf + 2;
+
+       /* Prevent escape via absolute paths or /../: */
+       while (local_file[0] == '/')
+               local_file++;
        if (local_file[0] == '.' || strstr(local_file, "/.")) {
                error_msg = "dot in file name";
                goto err;
        }
```

tftpd is a file server, it should only serve files from its base directory. Without a
DIR argument there is no chroot, so a file name starting with `/` (like `/etc/shadow`)
was used as an absolute path and escaped the base directory. tftpd often runs as root,
so a remote unauthenticated client could read or overwrite any file.

The fix is the `while (local_file[0] == '/') local_file++;` loop: it strips the leading
`/` so the name stays relative to the base directory. The commit also reworks
chroot/chdir ("make DIR work for non-root"), but that part is not the security fix.

## Build

```bash
# vulnerable = n-1 of the fix
git checkout -f b67f7b7d14ac98ca84491718d364b955d21a9cd5^

# fix header compile errors
sed -i 's/CONFIG_WERROR=y/# CONFIG_WERROR is not set/' .config
sed -i 's/CONFIG_TC=y/# CONFIG_TC is not set/' .config

# compile
make distclean && make defconfig
make -j"$(nproc)" CROSS_COMPILE=arm-linux-gnueabi- busybox

# strip + copy
arm-linux-gnueabi-strip busybox && cp busybox ../bins/tftp_vuln

# same for the patched version
git checkout -f b67f7b7d14ac98ca84491718d364b955d21a9cd5
make distclean && make defconfig
sed -i 's/CONFIG_WERROR=y/# CONFIG_WERROR is not set/' .config
sed -i 's/CONFIG_TC=y/# CONFIG_TC is not set/' .config
make -j"$(nproc)" CROSS_COMPILE=arm-linux-gnueabi- busybox
arm-linux-gnueabi-strip busybox && cp busybox ../bins/tftp_patched
```

## Diff

```bash
ghidriff bins/tftp_vuln bins/tftp_patched
```

Modified function with a code change: `FUN_000541e4` = `tftpd_main`
(identified by its strings: "dot in file name", "mode is not 'octet'", "malformed packet").

## The patch (from ghidriff)

```diff
-      puVar11 = &DAT_9;
-      if ((DAT_9 == '.') || (pcVar8 = strstr(&DAT_9,"/."), pcVar8 != (char *)0x0)) {
+      pcVar10 = &DAT_9;
+      do {
+        pcVar9 = pcVar10;
+        pcVar10 = pcVar9 + 1;
+      } while (*pcVar9 == '/');
+      if ((*pcVar9 == '.') || (pcVar10 = strstr(pcVar9,"/."), pcVar10 != (char *)0x0)) {
         iVar7 = 0x200;
-        pcVar8 = "dot in file name";
+        pcVar10 = "dot in file name";
       }
```

`&DAT_9` = `local_file` (the requested file name). The `do/while` loop is the
decompiled form of `while (local_file[0] == '/') local_file++;` — it skips the leading
slashes. Same fix as the source, found on the stripped binary.