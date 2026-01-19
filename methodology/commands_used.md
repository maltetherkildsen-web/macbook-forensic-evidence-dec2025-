# Verification Commands

These commands can be run on the affected MacBook Air M2 to verify the evidence presented in this repository. All commands require Terminal.app and some require administrator privileges.

## Basic System Information

```bash
# Get hardware information
system_profiler SPHardwareDataType

# Get macOS version
sw_vers
```

## Log Extraction Commands

### Full Logs from Incident Timeframe
```bash
log show --start "2025-12-22 03:14:00" --end "2025-12-22 03:50:00" --info
```

### Wake Events and Reasons
```bash
log show --predicate 'eventMessage contains "Wake reason"' \
    --start "2025-12-22 03:00:00" --end "2025-12-22 04:00:00"

log show --predicate 'eventMessage contains "cpu_start" OR eventMessage contains "arm_cpu_init"' \
    --start "2025-12-22 03:14:00" --end "2025-12-22 03:15:00"

log show --predicate 'eventMessage contains "clamshelled"' \
    --start "2025-12-22 03:14:00" --end "2025-12-22 03:15:00"
```

### NVRAM boot-image Events
```bash
log show --predicate 'eventMessage contains "boot-image"' \
    --start "2025-12-22 03:00:00" --end "2025-12-22 04:00:00"
```

### Battery and Critical Shutdown Events
```bash
log show --predicate 'eventMessage contains "Critical Shutdown" OR eventMessage contains "battCap"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"

log show --predicate 'eventMessage contains "battery"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"
```

### Charger Connection Events
```bash
log show --predicate 'eventMessage contains "charger connected"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"
```

### PowerChime Events
```bash
log show --predicate 'process == "PowerChime"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"

log show --predicate 'eventMessage contains "PowerChime"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"
```

### Login Attempts (opendirectoryd)
```bash
log show --predicate 'process == "opendirectoryd"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"

log show --predicate 'eventMessage contains "ODErrorCredentialsInvalid"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"
```

### loginwindow Process Activity
```bash
log show --predicate 'process == "loginwindow"' \
    --start "2025-12-22 03:49:00" --end "2025-12-22 03:50:00"
```

### USB-C Port Activity
```bash
log show --predicate 'eventMessage contains "USB-C" OR eventMessage contains "USBXDCI"' \
    --start "2025-12-22 03:14:00" --end "2025-12-22 03:15:00"
```

## Remote Access Verification

### Check SSH/Remote Login Status
```bash
sudo systemsetup -getremotelogin
```

### Check Remote Apple Events Status
```bash
sudo systemsetup -getremoteappleevents
```

### Search for SSH Daemon Activity
```bash
log show --predicate 'process == "sshd"' \
    --start "2025-12-22 03:00:00" --end "2025-12-22 04:00:00"
```

### Search for Apple Remote Desktop Activity
```bash
log show --predicate 'process == "ARDAgent"' \
    --start "2025-12-22 03:00:00" --end "2025-12-22 04:00:00"
```

### Search for Screen Sharing Activity
```bash
log show --predicate 'process == "screensharingd"' \
    --start "2025-12-22 03:00:00" --end "2025-12-22 04:00:00"
```

## Export Full Log Archive

```bash
# Export compressed log archive for the incident date
# (May be large - several GB)
sudo log collect --start "2025-12-22 00:00:00" --end "2025-12-23 00:00:00" \
    --output ~/Desktop/logs_22dec2025.logarchive
```

## Notes

- All timestamps are in local time (CET, UTC+1)
- Some commands require `sudo` (administrator password)
- Log data is stored in `/var/db/diagnostics/` and cannot be easily modified
- The `log show` command reads from the macOS Unified Logging System
- Logs are automatically rotated; older logs may be compressed or deleted
