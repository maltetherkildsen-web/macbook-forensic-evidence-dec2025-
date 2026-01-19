# Technical Background

This document explains the technical concepts and log sources used in this forensic analysis.

---

## macOS Unified Logging System

### Overview
macOS Unified Logging (introduced in macOS 10.12 Sierra) is a centralized logging system that:

- Records all system, application, and kernel events
- Uses millisecond-precision timestamps
- Stores logs in a compressed binary format at `/var/db/diagnostics/`
- Cannot be easily manipulated by regular users
- Requires root access to delete or modify
- Is designed for system diagnostics and forensic analysis

### Log Categories
| Category | Description |
|----------|-------------|
| Default | Standard informational messages |
| Info | Detailed informational messages |
| Debug | Debugging information (not persisted by default) |
| Error | Error conditions |
| Fault | Critical errors |

### Accessing Logs
```bash
# View logs with the log command
log show --predicate 'PREDICATE' --start "DATE" --end "DATE"
```

---

## Apple Silicon Security Architecture

### Overview
MacBook Air M2 uses Apple Silicon (T8112 chip) with hardware-based security features:

| Feature | Description |
|---------|-------------|
| Secure Enclave | Isolated security processor for credential storage |
| Secure Boot | Cryptographic verification of the entire boot chain |
| FileVault | Full-disk encryption using hardware acceleration |
| NVRAM Protection | Boot variables protected by security policy |

### Boot Security on Apple Silicon

On Apple Silicon Macs, the boot process is fundamentally different from Intel Macs:

1. **Boot ROM** - Immutable code in hardware
2. **iBoot** - First-stage bootloader, cryptographically signed
3. **macOS Kernel** - Verified before loading
4. **System Extensions** - Verified before loading

### NVRAM and boot-image

NVRAM (Non-Volatile Random Access Memory) stores boot configuration:

- `boot-image`: Specifies alternative boot source
- `boot-args`: Kernel boot arguments
- `StartupMute`: Audio on startup
- Security policy settings

**Critical limitation on Apple Silicon:**
The `boot-image` variable and security policy can ONLY be changed by a user who is:
1. Authenticated as an administrator
2. **Physically present at the Mac**

This is enforced at the hardware level by the Secure Enclave.

Source: [Apple Platform Security Guide](https://support.apple.com/guide/security/)

---

## Key Processes Explained

### loginwindow
- **Purpose**: Manages the graphical login screen
- **Location**: `/System/Library/CoreServices/loginwindow.app`
- **What it does**: Displays login UI, accepts password input, initiates user session
- **Significance**: If `loginwindow` handles authentication, input came from the PHYSICAL screen and keyboard

### opendirectoryd
- **Purpose**: macOS directory services and authentication daemon
- **What it does**: Verifies passwords against stored credentials
- **Error codes**:
  - `ODErrorCredentialsInvalid`: Wrong password
  - `ODErrorRecordNotFound`: User not found

### PowerChime
- **Purpose**: Plays the charging sound when power is connected
- **Trigger**: Hardware interrupt from MagSafe/USB-C power connection
- **Cannot be triggered by**: Software, remote commands, or any non-physical means

### sshd
- **Purpose**: SSH (Secure Shell) daemon for remote command-line access
- **Port**: 22
- **If present in logs**: Would indicate remote terminal access

### ARDAgent
- **Purpose**: Apple Remote Desktop agent
- **Port**: 3283
- **If present in logs**: Would indicate remote desktop control

### screensharingd
- **Purpose**: Screen Sharing daemon (VNC-compatible)
- **Port**: 5900
- **If present in logs**: Would indicate remote screen access

---

## Wake Reasons

When a Mac wakes from sleep, the kernel logs the wake reason:

| Wake Reason | Meaning |
|-------------|---------|
| `Host (0x01)` | Local hardware interaction (keyboard, trackpad, lid) |
| `Network` | Wake-on-LAN packet received |
| `Maintenance` | Scheduled maintenance task |
| `PowerButton` | Physical power button pressed |
| `USB` | USB device connected |
| `Bluetooth` | Bluetooth device activity |

The presence of `Wake reason: Host` indicates the wake was triggered by local hardware, not by network activity.

---

## Clamshell Mode

"Clamshell" refers to a laptop with its lid closed:

- `clamshelled: YES` = Lid is closed
- `clamshelled: NO` = Lid is open

If a Mac is in clamshell mode (`YES`) but wakes up, this indicates either:
1. External display connected (unlikely at 3am)
2. Keyboard/trackpad pressed (requires physical access)
3. Power connected (requires physical access)

---

## USB-C Configuration Channel (CC)

USB-C ports have a "Configuration Channel" (CC) pin that:
- Detects cable connection/orientation
- Negotiates power delivery
- Identifies device type

Log entries like `Port-USB-C@1: CC` indicate physical activity on the USB-C port - either cable connection or manipulation.

---

## SMC (System Management Controller)

The SMC manages:
- Power management
- Battery charging
- Thermal management
- LED indicators
- Keyboard backlight

SMC logs like `Critical Shutdown Requested` indicate hardware-level power state changes that cannot be faked by software.

---

## FileVault

FileVault is macOS full-disk encryption:
- Uses AES-XTS encryption
- Keys stored in Secure Enclave
- Requires password to decrypt disk at boot
- Even with physical access, data cannot be read without password

This is why the failed login attempts did not result in data compromise.

---

## References

1. Apple Platform Security Guide (2024)
   https://support.apple.com/guide/security/

2. Apple Developer Documentation - Logging
   https://developer.apple.com/documentation/os/logging

3. Apple Developer Documentation - Power Management
   https://developer.apple.com/documentation/iokit/iopmlib_h

4. macOS Internals by Jonathan Levin
