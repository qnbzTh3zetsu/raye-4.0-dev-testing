# Raye Linux 4.0 Dev — Hardware Testing Report

**Tester:** qnbz (`qnbzTh3zetsu`)  
**Date:** December 23, 2026  
**Device:** Dell Inspiron 13-7348

## 1. System Information

| Component | Specification |
|---|---|
| Manufacturer | Dell Inc. |
| Model | Inspiron 7348 |
| Operating System | Raye Linux 4.0 Dev |
| Kernel | 7.0.14-44r4-raye |
| CPU | Intel Core i5-5200U @ 2.20GHz |
| Graphics | Intel HD Graphics 5500 |
| Architecture | x86_64 |
| RAM | 7.7 GiB |
| Storage | TITAN128XP (119.2 GB) |

## 2. Hardware Testing Results

| Test | Result |
|---|---|
| Sound playback | PASS |
| Built-in camera | PASS |
| Bluetooth | PASS |
| Sleep and wake | PASS |
| Desktop icons and taskbar | PASS |

All four hardware functionality tests worked successfully.

## 3. Boot Time

Three startup attempts were observed.

**Observed boot-time range:** Approximately 5–20 seconds.

The three attempts appeared to have similar startup times. This is an estimated range, not three individually recorded stopwatch measurements.

## 4. Desktop Appearance

The desktop icons and taskbar appeared together after login, with no noticeable delay between them.

**Result: PASS**

## 5. System Verification

The installed operating system was verified through:

```bash
cat /etc/os-release
uname -r
```

The system identified itself as Raye Linux 4.0 Dev.

## 6. Conclusion

Raye Linux 4.0 Dev successfully ran on my Dell Inspiron 13-7348 during this testing session.

Sound, camera, Bluetooth, and sleep/wake functionality worked successfully. Desktop icons and the taskbar also appeared together.

These results document testing on one device and are not intended to represent performance across all hardware configurations.

**Tester:** qnbz  
**Status:** Hardware functionality checks passed.
