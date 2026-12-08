<p align="center">
  <img src="docs/images/banner.svg" alt="GNU m4 for OpenVMS: a DECterm window running m4, with the GNU head" width="100%">
</p>

# GNU m4 for OpenVMS

[![Release](https://img.shields.io/github/v/release/issinoho/vms-m4?label=release)](https://github.com/issinoho/vms-m4/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/issinoho/vms-m4/total?label=downloads)](https://github.com/issinoho/vms-m4/releases)
![OpenVMS](https://img.shields.io/badge/OpenVMS-IA64%20%7C%20x86--64%20%7C%20Alpha-blue)
[![License](https://img.shields.io/github/license/issinoho/vms-m4)](COPYING)

[GNU m4](https://www.gnu.org/software/m4/) (**1.4.21**), the macro processor, built natively for
OpenVMS on **IA64**, **x86-64** and **Alpha**, following m4's own releases. GNU Bison runs m4 to generate its
parsers: [GNU Bison for OpenVMS](https://github.com/issinoho/vms-bison) uses this m4. It belongs to
the same family as [GNU grep](https://github.com/issinoho/vms-grep),
[GNU sed](https://github.com/issinoho/vms-sed), [GNU awk](https://github.com/issinoho/vms-awk),
[GNU make](https://github.com/issinoho/vms-make),
[GNU diffutils](https://github.com/issinoho/vms-diffutils),
[GNU patch](https://github.com/issinoho/vms-patch),
[GNU Bison](https://github.com/issinoho/vms-bison), [flex](https://github.com/issinoho/vms-flex),
[GNU Wget](https://github.com/issinoho/vms-wget), [curl](https://github.com/issinoho/vms-curl),
[PCRE2](https://github.com/issinoho/vms-pcre2), [zlib](https://github.com/issinoho/vms-zlib),
[bzip2](https://github.com/issinoho/vms-bzip2), [XZ Utils](https://github.com/issinoho/vms-xz),
[Zstandard](https://github.com/issinoho/vms-zstd)
and [MariaDB](https://github.com/issinoho/vms-mariadb) for OpenVMS.

This repository holds **only our changes**: every build starts from the signed GNU release
tarball (Eric Blake's key, pinned in `keys/`), applies our patches and adds our VMS files.
As for grep, sed and Wget, m4's own `configure` runs on a Linux host with every compile and
link test sent to VSI C on the node, and MMS builds the result.

## Status

**Released: [v1.4.21-vms3](https://github.com/issinoho/vms-m4/releases/tag/v1.4.21-vms3)** for
x86-64 and Alpha (IA64 stays on [v1.4.21-vms1](https://github.com/issinoho/vms-m4/releases/tag/v1.4.21-vms1)
until its build node is reachable), the same code as vms2 with one fix: `m4 --help > file`
(or `PIPE m4 ... > file`, `DEFINE/USER SYS$OUTPUT`, a batch log) no longer writes one record per
character. The C RTL writes each unbuffered `putc`/`fputc`/small `fwrite` on stdout and stderr as its
own record; `vms_crtl_init.c` now sets `DECC$STDIO_CTX_EOL`, so the RTL writes a record per line (a site can
still override it with the logical name). `m4 --help > file` is 64 records, not 598 (534 of them one
character). m4's processed output was always fine.

| | IA64 (OpenVMS V8.4-2L3, VSI C 7.4) | x86-64 (OpenVMS E9.2-4, VSI C 7.7) | Alpha (OpenVMS V8.4-2L2, VSI C V7.4-002) |
|---|---|---|---|
| VSI C configure answers (Alpha shares the IA64-derived `config.h`) | yes | yes | shared (see `overlay/vms/config/vms-manual.site`) |
| Builds | yes (vms1) | yes (vms3) | yes (vms3) |
| Smoke test (expansion, `eval`, `include`, diversions, `syscmd`/`esyscmd` with DCL, output as lines, error status) | 9/9 (vms1) | 9/9 | 9/9 |
| `m4 --help` redirected to a file: whole-line records | not yet | 64 records | 64 records |
| Kit install, run from the kit, remove | clean (vms1) | clean (installed over vms1 on a node where Bison requires M4, so the removal was refused; see below) | clean |
| PCSI kit | [v1.4.21-vms1](https://github.com/issinoho/vms-m4/releases/tag/v1.4.21-vms1): `ISSINOHO-I64VMS-M4-V0104-21E1-1.PCSI` | [v1.4.21-vms3](https://github.com/issinoho/vms-m4/releases/tag/v1.4.21-vms3): `ISSINOHO-X86VMS-M4-V0104-21E3-1.PCSI` | [v1.4.21-vms3](https://github.com/issinoho/vms-m4/releases/tag/v1.4.21-vms3): `ISSINOHO-AXPVMS-M4-V0104-21E3-1.PCSI` (vms2 was `...21E2-1`) |

The Alpha is built with VSI C V7.4-002 (informational messages only: 99 `%CC-I-QUESTCOMPARE`, no
warnings or errors). Its `config.h` is the IA64-derived one, checked by compiling, linking and
preprocessing all 549 test programs of the IA64 configure run on the node (same verdict for every
one) plus a run-time probe. m4's own test suite needs GNV, which the Alpha node does not have, so only
the smoke test runs there.

**Requirements:** OpenVMS IA64, x86-64 or Alpha with VSI C and MMS (tested on IA64 V8.4-2L3
with VSI C 7.4, x86-64 E9.2-4 with VSI C 7.7, and Alpha V8.4-2L2 with VSI C V7.4-002). On the
host: git, bash, python3, gcc and make, curl, gpg, and ssh/sftp for the automated route. GNV
for m4's own test suite (not available on the Alpha node).

## On VMS

- **`syscmd` and `esyscmd`** run their command as DCL in a subprocess (`LIB$SPAWN`), its
  output collected in a temporary file in `SYS$SCRATCH`:
  `esyscmd(`write sys$output f$getsyi("NODENAME")')`. `syscmd`'s output goes to m4's
  output in sequence; `sysval` is 0 after success. OpenVMS has no `fork()`, which gnulib's
  process code needs, and the C RTL's `system()`/`popen()` fail or hang when m4's output is
  redirected to a file (patch 0007).
- **Exit status.** Under DCL a failed run has error severity, so `ON ERROR` works; under a
  GNV shell, `$?` is the exit code as on Unix (patch 0005, as in vms-wget).
- **Upper-case options in batch jobs.** Under the TRADITIONAL DCL parse style unquoted
  options reach m4 in lower case: `-D` (define) becomes `-d` (debug). Quote them
  (`"-DNAME=value"`) or `$ SET PROCESS/PARSE_STYLE=EXTENDED` first.

## Installing the kit

Download the kit for your architecture from the
[latest release](https://github.com/issinoho/vms-m4/releases/latest) and check it against
the release's `SHA256SUMS`. A kit downloaded through a non-VMS system loses its record
format, so restore that first, then install it:

```
$ SET FILE/ATTRIBUTE=(RFM:FIX,LRL:8192,MRS:8192,RAT:NONE) ISSINOHO-*-M4-V0104-21E3-1.PCSI
$ PRODUCT INSTALL M4 /PRODUCER=ISSINOHO /SOURCE=dev:[dir]
$ @M4$ROOT:[000000]M4$SETUP.COM
```

It installs `[M4.BIN]M4.EXE`, `M4$SETUP.COM` (defines the `m4` command; add it to
`LOGIN.COM` or `SYLOGIN.COM`), the manual in `[M4.DOC]`, and `SYS$STARTUP:M4$STARTUP.COM`,
which defines `M4$ROOT` (add `$ @SYS$STARTUP:M4$STARTUP.COM` to
`SYS$MANAGER:SYSTARTUP_VMS.COM` to define it at every boot). `PRODUCT REMOVE M4` removes it.

## Patches

| Patch | Purpose |
|---|---|
| 0001 | `lib/dynarray.h`, `lib/scratch_buffer.h`: include the generated `*.gl.h` headers as `*_gl.h` (VSI C cannot include a name with two dots). |
| 0002 | `lib/getprogname.c`: VMS implementation. |
| 0003 | `lib/malloc/scratch_buffer.h`: avoid the member name `__align`, a VSI C keyword. |
| 0004 | `configure`: look for `struct sched_param` in `<pthread.h>` for host `openvms*`. |
| 0005 | `lib/stdlib.in.h`: route `exit()` through `vms_exit()` for an error-severity status under DCL. |
| 0006 | `lib/config.hin`: undefine VSI C's `<assert.h>` guard so `assert` comes back after gnulib's `#undef`. |
| 0007 | `src/builtin.c`: `syscmd` and `esyscmd` through `LIB$SPAWN` on VMS. |
| 0008 | `lib/*.c`: include `float+.h` as `float_plus.h` (VSI C does not find a name with `+`). |

0001-0006 are the gnulib fixes of the sed and Wget ports.

## How to build

Set up `tools/nodes.conf` as described in
[vms-grep's README](https://github.com/issinoho/vms-grep#2b-build-on-vms-from-the-host-over-ssh).

```sh
git clone https://github.com/issinoho/vms-m4.git
cd vms-m4
tools/vms_configure.sh ia64 # VSI C configure run, about an hour (once per m4 release; the Alpha reuses the IA64 answers)
tools/prepare.sh            # fetch + verify, patch, configure with the VSI C answers, MMS lists
tools/build.sh ia64         # upload, then @[.VMS]BUILD on the node (MMS); ia64, x86 or alpha (batch job)
tools/test.sh ia64          # smoke test
tools/kit.sh ia64           # PCSI kit -> out/kits/
```

## Roadmap

1. m4's own test suite under GNV, as for grep and sed.
2. Offer patch 0007 (`syscmd`/`esyscmd` on VMS) to m4, and the gnulib fixes to gnulib.
3. ~~A port to OpenVMS **Alpha**.~~ Done: see Status (Alpha kit).

## The family

This port is one of a family of ports and tools for OpenVMS, each following its upstream
releases. [openvms.issinoho.com](https://openvms.issinoho.com) lists them all, with the
newest kit for each architecture taken from their GitHub releases.

## Artwork

`docs/images/banner.svg` and `docs/images/icon.svg` were made for this project in the style
of classic DECwindows and VT terminals, like those of its sibling ports. The GNU head is by
Aurelio A. Heckert, used under the terms on <https://www.gnu.org/graphics/heckert_gnu.html>.

## Licence

GNU m4 is free software under the GNU General Public License, version 3 or later; see
`COPYING`. Our patches and VMS files are distributed under the same terms.

OpenVMS is a trademark of VMS Software, Inc. This project is not affiliated with VMS
Software, Inc. or with the GNU project.
