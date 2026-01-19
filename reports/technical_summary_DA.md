# Teknisk Opsummering

**Hændelsesdato:** 22. december 2025, kl. 03:14-03:50
**Enhed:** MacBook Air M2 (Apple Silicon T8112)
**Rapport genereret:** 19. januar 2026

---

## Tekniske fund fra macOS Unified Logging System

### 1. Wake Event kl. 03:14:51
```
kernel: Wake reason: Host (0x01)
kernel: arm_cpu_init(): cpu 0 online
kernel: cpu_start() cpu: 1-7
apsd: clamshelled: YES, inDarkWake: YES
```
- `Wake reason: Host (0x01)` = Lokal hardware-interaktion (tastatur/trackpad/låg)
- Alle 8 CPU-kerner aktiveres inden for 90 mikrosekunder
- `clamshelled: YES` = Computeren var i lukket position men vågnede alligevel
- Kan ikke trigges remote.

### 2. Clamshell Status
```
apsd: clamshelled: YES, inFullWake: NO, inDarkWake: YES
```
- Computeren var lukket (låget nede) men vågnede
- På en MacBook sker dette KUN ved fysisk åbning af låg, tryk på tastatur, eller tilslutning af ekstern skærm
- Kan ikke trigges remote.

### 3. USB-C Configuration Channel Aktivitet
```
kernel: IOPortTransportState::handleMetadataChanges(): [Port-USB-C@1: CC]
kernel: IOPortTransportState::handleMetadataChanges(): [Port-USB-C@2: CC]
```
- CC = Configuration Channel (fysisk pin i USB-C stikket)
- Begge USB-C porte registrerer metadata changes
- CC-pin detekterer fysisk kabeltilslutning
- Kan ikke trigges remote.

### 4. NVRAM boot-image Events
```
kernel: [Subsystem: nvram] [Event: delete] boot-image  (gentaget 13 gange)
kernel: [Subsystem: nvram] [Event: write] boot-image as data with size 0x12  (kl. 03:49:16)
```
- `boot-image` = NVRAM-variabel der specificerer alternativ boot-kilde (Recovery, USB, Target Disk Mode)
- På Apple Silicon (M2/T8112) kan boot-image KUN ændres via fysisk power-knap (hold 10+ sek for Recovery Mode)
- Kan IKKE ændres via SSH, terminal, ARD, eller nogen form for netværksadgang - selv med root
- Apple dokumentation: "requires authentication by a user who is physically present at the Mac"
- Kan ikke trigges remote.

### 5. SMC Critical Battery
```
kernel: (RTBuddy) [SMC:extPwrMac.cpp:321] battCap=0, AcPwr=0
kernel: (RTBuddy) [SMC:battery.cpp:1007] Critical Shutdown Requested
```
- `battCap=0` = Batteri på 0%
- `AcPwr=0` = Ingen AC-strøm tilsluttet
- `Critical Shutdown Requested` gentages hvert sekund i 10 sekunder (03:49:09-03:49:18)
- SMC (System Management Controller) krævede øjeblikkelig nedlukning
- Hardware-niveau hændelse.

### 6. Charger State Change
```
routined: charger connected state changed from, Disconnected, to, Connected
```
- Fysisk tilstandsændring i strømkredsløb
- Registreret kl. 03:49:37, umiddelbart efter critical battery warnings
- Kan kun ske ved fysisk tilslutning af kabel.

### 7. PowerChime Process
```
PowerChime: userIsActive = 1, displayIsAwake = 1
audiomxd: "output_running": true (PowerChime afspillede lyd)
```
- PowerChime = systemproces der afspiller oplader-lyd
- `userIsActive = 1` = Brugeraktivitet detekteret
- `output_running: true` = Lyd blev faktisk afspillet
- PowerChime trigges KUN ved fysisk MagSafe/USB-C strømtilslutning via hardware-interrupt
- Kan IKKE simuleres via software eller remote access.

### 8. Autentificering via loginwindow
```
loginwindow: (CFOpenDirectory) Open a given node
loginwindow: (CFOpenDirectory) Set the credentials used for node operations
```
- `loginwindow` = Grafisk login-skærm proces (vises på fysisk skærm)
- Ikke `sshd` (SSH), ikke `ARDAgent` (Apple Remote Desktop), ikke `screensharingd` (Screen Sharing)
- Login blev forsøgt via den fysiske login-skærm.

### 9. Tre ODErrorCredentialsInvalid
```
opendirectoryd: Authentication failed: ODErrorCredentialsInvalid  (03:49:39.820)
opendirectoryd: Authentication failed: ODErrorCredentialsInvalid  (03:49:40.024)
opendirectoryd: Authentication failed: ODErrorCredentialsInvalid  (03:49:40.587)
```
- Tre forkerte passwords inden for 0.77 sekunder
- SecureToken og Shadowhash verificering fejlede begge
- User GUID: 42EE7787-66D6-40F1-A264-9DD7CC609E69

### 10. Remote Login Status
```
$ sudo systemsetup -getremotelogin
Remote Login: Off
```
- SSH-daemon (sshd) var IKKE aktiv
- Port 22 var lukket
- Ingen mulighed for kommandolinje-fjernadgang.

### 11. Ingen ARDAgent Logs
```
$ log show --predicate 'process == "ARDAgent"' --start "2025-12-22 03:00:00" --end "2025-12-22 04:00:00"
Resultat: Ingen entries
```
- Apple Remote Desktop var IKKE i brug.

### 12. Ingen screensharingd Logs
```
$ log show --predicate 'process == "screensharingd"' --start "2025-12-22 03:00:00" --end "2025-12-22 04:00:00"
Resultat: Ingen entries
```
- Screen Sharing (VNC) var IKKE aktiv.

### 13. AppleTopCaseHIDEventDriver
```
kernel: (AppleTopCaseHIDEventDriver) processWakeReason Wake reason: Host (0x01)
```
- TopCase HID driver = Built-in tastatur og trackpad
- Input kom fra det indbyggede tastatur/trackpad, ikke ekstern enhed eller netværk.

---

## Opsummering

| # | Hændelse | Kan trigges remote? |
|---|----------|---------------------|
| 1 | Wake reason: Host | Nej |
| 2 | Clamshell wake | Nej |
| 3 | USB-C CC aktivitet | Nej |
| 4 | NVRAM boot-image ændring | Nej (kræver fysisk power-knap på Apple Silicon) |
| 5 | SMC Critical Battery | Hardware-niveau |
| 6 | Charger tilslutning | Nej (fysisk kabel) |
| 7 | PowerChime | Nej (hardware-interrupt) |
| 8 | loginwindow autentificering | Nej (fysisk skærm) |
| 9 | Fejlede login-forsøg | Via fysisk UI |
| 10 | SSH deaktiveret | N/A |
| 11 | ARD ikke i brug | N/A |
| 12 | Screen Sharing ikke aktiv | N/A |
| 13 | TopCase HID input | Nej (built-in hardware) |
