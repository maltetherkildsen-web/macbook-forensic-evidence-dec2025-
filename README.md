# Forensic Evidence: Unauthorized Physical Access to MacBook Air M2

**Incident Date:** December 22, 2025, 03:14 - 03:50 CET
**Device:** MacBook Air M2 (Apple Silicon T8112)
**Location:** Computer was in Aarhus, Denmark. Owner was in Ikast, Denmark.
**Report Generated:** January 19, 2026

---

## Purpose of This Repository

This repository serves as a **timestamped, immutable record** of forensic evidence extracted from macOS Unified Logging System. The git commit history provides cryptographic verification that this documentation was created on January 19, 2026, and has not been altered since.

**This is NOT a claim or conclusion - it is raw technical data and analysis.**

---

## Summary of Technical Findings

The following events were recorded in macOS system logs during the incident timeframe:

| Time | Event | Log Source |
|------|-------|------------|
| 03:14:51 | System wake with `Wake reason: Host (0x01)` | kernel |
| 03:14:51 | `clamshelled: YES` (lid closed but system woke) | apsd |
| 03:14:51 | USB-C CC (Configuration Channel) activity on both ports | kernel |
| 03:30:06 | `[nvram] [Event: delete] boot-image` (2x) | kernel |
| 03:46:39 | `[nvram] [Event: delete] boot-image` (2x) | kernel |
| 03:49:09 | `battCap=0, AcPwr=0` - Critical battery state | kernel/SMC |
| 03:49:09-18 | `Critical Shutdown Requested` (10x, every second) | kernel/SMC |
| 03:49:16 | `[nvram] [Event: write] boot-image` | kernel |
| 03:49:37 | `charger connected state changed: Disconnected -> Connected` | routined |
| 03:49:39 | PowerChime: `userIsActive = 1`, `output_running: true` | PowerChime/audiomxd |
| 03:49:39.820 | `Authentication failed: ODErrorCredentialsInvalid` | opendirectoryd |
| 03:49:40.024 | `Authentication failed: ODErrorCredentialsInvalid` | opendirectoryd |
| 03:49:40.587 | `Authentication failed: ODErrorCredentialsInvalid` | opendirectoryd |
| 03:49:33-39 | `loginwindow: (CFOpenDirectory) Open a given node` | loginwindow |

### Remote Access Status at Time of Incident
```
$ sudo systemsetup -getremotelogin
Remote Login: Off
```

No logs found for: `ARDAgent`, `screensharingd`, or `sshd` processes during incident timeframe.

---

## Repository Structure

```
.
├── README.md                           # This file
├── evidence/
│   ├── raw-logs/                       # Unmodified log extracts
│   │   ├── 01_wake_events.txt
│   │   ├── 02_nvram_boot_image.txt
│   │   ├── 03_battery_critical.txt
│   │   ├── 04_charger_powerchime.txt
│   │   ├── 05_login_attempts.txt
│   │   ├── 06_loginwindow_activity.txt
│   │   └── 07_remote_access_status.txt
│   └── extracts/                       # Filtered/relevant sections
│       └── timeline_extract.txt
├── reports/
│   ├── technical_summary_DA.md         # Danish technical summary
│   └── forensic_report_DA.html         # Full forensic report (Danish)
└── methodology/
    ├── commands_used.md                # Terminal commands for verification
    ├── technical_background.md         # Explanation of log sources
    ├── counterarguments_DA.md          # Refutation of alternative explanations (Danish)
    └── counterarguments_EN.md          # Refutation of alternative explanations (English)
```

---

## Technical Details

### 1. Wake Reason Analysis

```
2025-12-22 03:14:51.769457+0100 kernel: (AppleTopCaseHIDEventDriver)
    Wake reason: Host (0x01)
```

- `Wake reason: Host` = Local hardware interaction (keyboard/trackpad/lid)
- `Wake reason: Network` = Wake-on-LAN (NOT present)
- `Wake reason: Maintenance` = Scheduled task (NOT present)

### 2. NVRAM boot-image Events

```
2025-12-22 03:30:06.634976+0100 kernel: [Subsystem: nvram] [Event: delete] boot-image
2025-12-22 03:49:16.958827+0100 kernel: [Subsystem: nvram] [Event: write] boot-image as data with size 0x12
```

On Apple Silicon (M2), NVRAM boot-image can only be modified via:
- Physical power button hold (Recovery Mode)
- Physical power button at startup (Startup Options)
- Apple Configurator 2 (requires physical USB connection)

It cannot be modified via SSH, terminal commands, or any network access.

### 3. Critical Battery + Charger Connection

```
2025-12-22 03:49:09.417055+0100 kernel: battCap=0, AcPwr=0
2025-12-22 03:49:09.417121+0100 kernel: Critical Shutdown Requested
[repeats every second for 10 seconds]

2025-12-22 03:49:37.090729+0100 routined: charger connected state changed from, Disconnected, to, Connected
```

PowerChime confirmation:
```
2025-12-22 03:49:39.908289+0100 PowerChime: userIsActive = 1
2025-12-22 03:49:40.263979+0100 audiomxd: "output_running": true
```

PowerChime only triggers on physical cable connection.

### 4. Login Attempts via loginwindow

```
2025-12-22 03:49:33.661847+0100 loginwindow: (CFOpenDirectory) Open a given node
2025-12-22 03:49:39.820029+0100 opendirectoryd: Authentication failed: ODErrorCredentialsInvalid
2025-12-22 03:49:40.023977+0100 opendirectoryd: Authentication failed: ODErrorCredentialsInvalid
2025-12-22 03:49:40.587128+0100 opendirectoryd: Authentication failed: ODErrorCredentialsInvalid
```

- Process: `loginwindow` (graphical login screen)
- NOT: `sshd` (SSH), `ARDAgent` (Apple Remote Desktop), `screensharingd` (Screen Sharing)

---

## Verification Commands

Anyone with access to the affected device can verify these findings:

```bash
# Full logs from incident timeframe
log show --start "2025-12-22 03:14:00" --end "2025-12-22 03:50:00" --info

# NVRAM boot-image events
log show --predicate 'eventMessage contains "boot-image"' \
    --start "2025-12-22 03:00:00" --end "2025-12-22 04:00:00"

# Login attempts
log show --predicate 'process == "opendirectoryd"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"

# PowerChime events
log show --predicate 'process == "PowerChime"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"

# Battery/charger events
log show --predicate 'eventMessage contains "charger" OR eventMessage contains "Critical"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"

# Remote login status
sudo systemsetup -getremotelogin

# Wake reasons
log show --predicate 'eventMessage contains "Wake reason"' \
    --start "2025-12-22 03:00:00" --end "2025-12-22 04:00:00"
```

---

## About macOS Unified Logging

macOS Unified Logging System (introduced in macOS 10.12):
- Records all system events with millisecond precision
- Stored in compressed binary database at `/var/db/diagnostics/`
- Cannot be easily manipulated by regular users
- Requires root access to delete or modify
- Designed for forensic analysis

---

## Refutation of Alternative Explanations

Several alternative explanations have been considered and refuted. See the full analysis in:
- [counterarguments_EN.md](methodology/counterarguments_EN.md) (English)
- [counterarguments_DA.md](methodology/counterarguments_DA.md) (Danish)

### Summary of Refuted Explanations

| Alternative Explanation | Why It Cannot Explain the Evidence |
|------------------------|-----------------------------------|
| **Unstable/dying battery** | Battery level *increased* from 0% to 1%. Energy cannot be created from nothing. A dying battery cannot generate new charge. |
| **Normal system processes** | System processes don't guess passwords. `ODErrorCredentialsInvalid` means wrong passwords were actively entered. |
| **Remote access/hacking** | All remote services were OFF. More importantly: a remote attacker cannot physically connect a power cable. |
| **Software bugs** | 6+ independent hardware/software systems (USB-C PD, SMC, Audio, Security, loginwindow, NVRAM) would all need to fail simultaneously and produce a coherent narrative. |
| **Flag inconsistency** | Software flags can lag behind, but hardware events (charger connection, battery increase, audio playback) are independent physical measurements. |

### The Irrefutable Physical Evidence

These events **cannot occur without physical presence**, regardless of any software state:

1. **`charger connected: Disconnected -> Connected`** - Requires physical cable insertion
2. **`battery level: 0 → 1`** - Requires external power (thermodynamics)
3. **`PowerChime: output_running: true`** - Hardware interrupt from USB-C PD chip
4. **`loginwindow` + `ODErrorCredentialsInvalid`** - Physical keyboard input on login screen

---

## Disclaimer

This repository contains technical data extracted from macOS system logs. The data is presented as-is without interpretation of intent or identity. The purpose is to create a timestamped record for potential legal proceedings.

---

## License

This documentation is provided for evidentiary purposes. The raw log data is system-generated and not subject to copyright.
