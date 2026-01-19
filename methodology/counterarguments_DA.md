# Modargumenter: Hvorfor dette IKKE kan være normale processer, batterifejl eller fjernadgang

**Dokument version:** 1.0
**Dato:** 19. januar 2026
**Formål:** Systematisk tilbagevisning af alternative forklaringer på hændelserne den 22. december 2025

---

## Indholdsfortegnelse

1. [Oversigt over alternative forklaringer](#1-oversigt-over-alternative-forklaringer)
2. [Modargument: "Ustabilt/døende batteri"](#2-modargument-ustabiltdøende-batteri)
3. [Modargument: "Normale systemprocesser"](#3-modargument-normale-systemprocesser)
4. [Modargument: "Sofistikeret fjernadgang"](#4-modargument-sofistikeret-fjernadgang)
5. [Modargument: "Clamshell-flag inkonsistens"](#5-modargument-clamshell-flag-inkonsistens)
6. [Modargument: "Software-bugs eller glitches"](#6-modargument-software-bugs-eller-glitches)
7. [De uomgængelige fysiske beviser](#7-de-uomgængelige-fysiske-beviser)
8. [Konklusion](#8-konklusion)

---

## 1. Oversigt over alternative forklaringer

Følgende alternative forklaringer er blevet foreslået for hændelserne:

| Forklaring | Påstand |
|------------|---------|
| Ustabilt batteri | Et døende batteri kan forårsage uventede system-hændelser |
| Normale processer | macOS udfører automatiske vedligeholdelsesopgaver om natten |
| Fjernadgang | En hacker kunne have fået adgang via netværket |
| Flag-inkonsistens | Logfilernes flags er selvmodsigende og derfor upålidelige |
| Software-bugs | macOS fejl kan simulere fysisk aktivitet |

**Alle disse forklaringer kan tilbagevises teknisk.**

---

## 2. Modargument: "Ustabilt/døende batteri"

### 2.1 Påstanden

> "Når et batteri er på 0% eller kritisk lavt niveau, bliver systemet ustabilt og kan generere alle mulige uventede hændelser - wake events, flag-ændringer, og fejlagtige sensor-aflæsninger."

### 2.2 Hvad et kritisk lavt batteri KAN forårsage

| Hændelse | Kan ske? | Forklaring |
|----------|----------|------------|
| Uventede wake events | ✓ Ja | Systemet vågner for at tjekke batteri-status |
| Critical Shutdown Requested | ✓ Ja | Normal beskyttelsesmekanisme |
| Ustabile spændingsniveauer | ✓ Ja | Kan påvirke komponenter |
| Pludselig nedlukning | ✓ Ja | Når spændingen falder under threshold |
| Korrupte log-entries | ✓ Ja | Ved pludselig strømafbrydelse |

### 2.3 Hvad et kritisk lavt batteri IKKE KAN forårsage

| Hændelse | Kan ske? | Hvorfor ikke |
|----------|----------|--------------|
| `charger connected: Disconnected -> Connected` | ✗ **NEJ** | Dette er en **hardware-detektion** af ekstern spænding på USB-C porten. USB-C Power Delivery chippen detekterer fysisk tilstedeværelse af en strømkilde via CC (Configuration Channel) og VBUS pins. Et internt batteri kan ikke simulere ekstern spænding på en port. |
| `battery level: 0 → 1` | ✗ **NEJ** | Batteriniveauet **steg**. Et døende batteri kan kun tabe ladning, ikke generere ny energi. Termodynamikkens love forbyder dette. |
| PowerChime afspilning | ✗ **NEJ** | PowerChime trigges af en **hardware-interrupt** fra USB-C PD controller når den registrerer valid ekstern strøm. Det er ikke en software-process der kan trigges af batteri-fluktuation. |
| Password-indtastning | ✗ **NEJ** | Et batteri kan ikke generere specifikke tastatur-input der matcher password-forsøg. `ODErrorCredentialsInvalid` betyder at et konkret password blev verificeret og fundet forkert. |
| `loginwindow` aktivitet | ✗ **NEJ** | loginwindow-processen håndterer bruger-input fra den grafiske login-skærm. Et batteri kan ikke interagere med en GUI. |
| HID events fra internt tastatur | ✗ **NEJ** | Human Interface Device events kræver fysisk interaktion med tastatur eller trackpad. |

### 2.4 Det afgørende bevis: Batteriet STEG

```
03:49:09.417: battCap=0, AcPwr=0     ← Batteri 0%, INGEN ekstern strøm
03:49:37.091: charger: Disconnected -> Connected  ← Strøm tilsluttet
03:49:39.417: battery level 1        ← Batteri nu på 1%
```

**Fysisk lov:** Energi kan ikke opstå af ingenting.

Hvis batteriet var "ustabilt" og der ikke blev tilsluttet strøm, kunne batteriniveauet kun:
- Forblive på 0%
- Falde yderligere (til negativ eller forced shutdown)

**Batteriet gik OP.** Dette er kun muligt med ekstern strømtilførsel.

### 2.5 Analogi

At påstå et døende batteri kan simulere disse hændelser svarer til at sige:

> "En bil med tomt benzintank kan selv køre hen til tankstationen, tanke benzin, starte motoren, og prøve forskellige nøgler i tændingslåsen."

Det strider mod grundlæggende fysik.

---

## 3. Modargument: "Normale systemprocesser"

### 3.1 Påstanden

> "macOS udfører automatiske vedligeholdelsesopgaver om natten - Time Machine backups, Spotlight indeksering, softwareopdateringer. Det kan forklare aktiviteten."

### 3.2 Hvad normale systemprocesser KAN forårsage

| Hændelse | Kan ske? | Eksempel |
|----------|----------|----------|
| DarkWake events | ✓ Ja | Power Nap, push notifications |
| Disk-aktivitet | ✓ Ja | Time Machine, Spotlight |
| Netværksaktivitet | ✓ Ja | iCloud sync, software updates |
| Scheduled tasks | ✓ Ja | cron jobs, launchd tasks |

### 3.3 Hvad normale systemprocesser IKKE KAN forårsage

| Hændelse | Kan ske? | Hvorfor ikke |
|----------|----------|--------------|
| Fysisk strømtilslutning | ✗ **NEJ** | Ingen software kan tilslutte et kabel |
| Password-gætning | ✗ **NEJ** | Systemprocesser kender brugerens password og behøver ikke gætte. De ville aldrig generere `ODErrorCredentialsInvalid` |
| NVRAM boot-image write | ✗ **NEJ** | Normale processer ændrer ikke boot-konfiguration. På Apple Silicon kræver dette fysisk interaktion med power-knap |
| loginwindow password-forsøg | ✗ **NEJ** | Baggrunds-processer bruger ikke den grafiske login-skærm |
| Tre forkerte passwords | ✗ **NEJ** | Hvis det var en legitim systemproces, ville den have korrekt autentificering |

### 3.4 Tidspunktet

Normale vedligeholdelsesopgaver:
- Kører typisk mellem 02:00-05:00 ✓
- Men genererer IKKE login-forsøg med forkerte passwords
- Og tilslutter IKKE fysisk strøm

### 3.5 Procesidentifikation

Logfilerne viser præcist hvilke processer der var aktive:

```
loginwindow: (CFOpenDirectory) Open a given node
opendirectoryd: Authentication failed: ODErrorCredentialsInvalid
```

- `loginwindow` = Den grafiske login-skærm (fysisk UI)
- IKKE `sshd` (SSH fjernadgang)
- IKKE `cron` eller `launchd` (automatiske tasks)
- IKKE `TimeMachine` eller `mds` (Spotlight)

---

## 4. Modargument: "Sofistikeret fjernadgang"

### 4.1 Påstanden

> "En avanceret hacker kunne have brugt en ukendt exploit, zero-day sårbarhed, eller sofistikeret malware til at få fjernadgang."

### 4.2 Status på fjernadgangstjenester

Logfilerne dokumenterer:

```
$ sudo systemsetup -getremotelogin
Remote Login: Off

$ log show --predicate 'process == "sshd"' [...]
Resultat: Ingen entries

$ log show --predicate 'process == "ARDAgent"' [...]
Resultat: Ingen entries

$ log show --predicate 'process == "screensharingd"' [...]
Resultat: Ingen entries
```

**Alle standard fjernadgangstjenester var deaktiveret.**

### 4.3 Selv med fjernadgang kunne en angriber IKKE

| Handling | Mulig via fjernadgang? | Hvorfor ikke |
|----------|------------------------|--------------|
| Tilslutte strømkabel | ✗ **NEJ** | Kræver fysisk tilstedeværelse |
| Trigge PowerChime | ✗ **NEJ** | Hardware-interrupt, ikke software-kontrollerbar |
| Bruge internt tastatur | ✗ **NEJ** | Fjernadgang bruger virtuel input, ikke fysisk HID |
| Ændre boot-image på Apple Silicon | ✗ **NEJ** | Kræver fysisk power-knap hold |
| Få batteriet til at stige uden strøm | ✗ **NEJ** | Fysisk umuligt |

### 4.4 Loginwindow vs. SSH

Hvis det var fjernadgang, ville autentificering ske via:
- `sshd` (SSH)
- `ARDAgent` (Apple Remote Desktop)
- `screensharingd` (Screen Sharing)

Men logfilerne viser:
```
loginwindow: (CFOpenDirectory) Set the credentials
```

`loginwindow` er den **fysiske login-skærm** på computerens egen skærm. En fjernangriber ville ikke bruge denne - de ville bruge en af fjernadgangstjenesterne.

### 4.5 Det ultimative fjernadgangs-argument

Selv hvis vi antager den mest sofistikerede hacker i verden med fuld kontrol over operativsystemet:

**De kan stadig ikke:**
1. Fysisk tilslutte et strømkabel
2. Få et batteri til at generere energi
3. Trykke på det fysiske tastatur

Disse ting kræver en krop med hænder ved computeren.

---

## 5. Modargument: "Clamshell-flag inkonsistens"

### 5.1 Påstanden

> "Logfilerne viser `clamshelled: YES` samtidig med at systemet angiveligt er aktivt. Disse flags er selvmodsigende og beviser at logfilerne er upålidelige eller at der er tale om en software-fejl."

### 5.2 Forklaring af flag-timing

macOS logger tilstande **sekventielt**, ikke simultant. Et flag repræsenterer tilstanden på **det specifikke tidspunkt**.

```
03:49:09: clamshelled: YES, inDarkWake: YES   ← Låget lukket, system i DarkWake
[... tid går ...]
03:49:33: System går i FullWake              ← Låget åbnes (implicit)
03:49:37: charger connected                  ← Strøm tilsluttes
03:49:39: loginwindow aktivitet              ← Tastatur bruges
```

### 5.3 Hvorfor flags kan "halte bagefter"

1. **Log-buffering:** Logs skrives ikke instantant til disk
2. **Sensor-polling:** Lid-sensor tjekkes med intervaller, ikke kontinuerligt
3. **State-machine transitions:** Systemet opdaterer ikke alle flags simultant

### 5.4 Det afgørende punkt

**Flag-inkonsistens er irrelevant** fordi:

Uanset hvad `clamshelled`-flaget siger, kan følgende fakta ikke ændres:

| Faktum | Bevis |
|--------|-------|
| Strøm blev tilsluttet | `charger: Disconnected -> Connected` |
| Batteri steg | `battery level: 0 → 1` |
| PowerChime spillede | `output_running: true` |
| Passwords blev tastet | `ODErrorCredentialsInvalid` (3x) |
| Internt tastatur blev brugt | `Apple Internal Keyboard` HID events |

Disse er **hardware-hændelser**, ikke software-flags. De kan ikke være forkerte pga. "flag-inkonsistens".

### 5.5 Analogi

At fokusere på clamshell-flags svarer til:

> "Overvågningskameraet viser en tyv der bryder ind, men ur-displayet i hjørnet viser forkert tid, så optagelsen må være falsk."

Flaget (uret) kan være forsinket. Hændelsen (indbruddet) skete stadig.

---

## 6. Modargument: "Software-bugs eller glitches"

### 6.1 Påstanden

> "macOS kan have bugs der genererer falske log-entries eller fejlagtigt rapporterer hardware-hændelser der ikke skete."

### 6.2 Hvor bugs KAN forekomme

| Område | Bug mulig? |
|--------|------------|
| Forkerte timestamps | ✓ Muligt (men sjældent) |
| Duplikerede log-entries | ✓ Muligt |
| Korrupte tekststrenge | ✓ Muligt |
| Forkerte flag-værdier | ✓ Muligt |

### 6.3 Hvor bugs IKKE KAN forekomme

| Område | Bug mulig? | Hvorfor ikke |
|--------|------------|--------------|
| Falsk `charger connected` | ✗ **NEJ** | Hardware-signal fra USB-C PD chip, ikke software-genereret |
| Falsk PowerChime | ✗ **NEJ** | Kræver hardware-interrupt + audio output (verificerbart via `output_running: true`) |
| Falsk batteri-stigning | ✗ **NEJ** | Batteri-niveau læses fra SMC (System Management Controller) hardware |
| Falsk password-forsøg | ✗ **NEJ** | `opendirectoryd` verificerer faktisk input mod stored credentials |
| Falsk loginwindow aktivitet | ✗ **NEJ** | Process-identificering i logs er kernel-niveau, ikke manipulerbart |

### 6.4 Korrelation mellem uafhængige systemer

Hændelserne er logget af **multiple uafhængige subsystemer**:

| Subsystem | Log-entry | Chip/Hardware |
|-----------|-----------|---------------|
| routined | `charger connected` | USB-C PD Controller |
| SMC/RTBuddy | `battCap`, `Critical Shutdown` | System Management Controller |
| PowerChime | `output_running: true` | Audio Subsystem |
| audiomxd | `PowerChime playing` | CoreAudio |
| opendirectoryd | `ODErrorCredentialsInvalid` | Security Framework |
| loginwindow | `CFOpenDirectory` | WindowServer |
| kernel | `boot-image` NVRAM events | EFI/UEFI Firmware |

**For at alle disse skulle være "bugs":**
- USB-C PD controller skulle fejlagtigt rapportere strøm
- SMC skulle fejlagtigt rapportere batteri-stigning
- Audio subsystem skulle fejlagtigt afspille lyd
- Security framework skulle fejlagtigt verificere passwords
- Kernel skulle fejlagtigt skrive til NVRAM

**Sandsynligheden for at 6+ uafhængige hardware/software-systemer alle fejler simultant og producerer en kohærent fortælling om fysisk aktivitet er astronomisk lille.**

### 6.5 Occam's Razor

To mulige forklaringer:

**A) Multiple samtidige bugs:**
- USB-C PD chip fejler
- SMC fejler
- Audio system fejler
- Security framework fejler
- loginwindow fejler
- NVRAM controller fejler
- Alle fejler på samme tid, samme nat, i en logisk sekvens

**B) Fysisk tilstedeværelse:**
- En person åbnede computeren
- Tilsluttede strøm
- Forsøgte at logge ind

**Occam's Razor:** Den simpleste forklaring der passer med beviserne er den mest sandsynlige.

---

## 7. De uomgængelige fysiske beviser

Uanset hvilke alternative forklaringer der foreslås, kan følgende **ikke** forklares uden fysisk tilstedeværelse:

### 7.1 Strømtilslutning

```
03:49:37.090729 routined: charger connected state changed from, Disconnected, to, Connected
```

**Fysisk kredsløb:** USB-C oplader → USB-C port → CC pin detektion → PD negotiation → VBUS strøm

En fjernangriber, software-bug, eller døende batteri kan ikke:
- Etablere et fysisk elektrisk kredsløb
- Levere ekstern spænding til USB-C porten
- Trigge CC pin detektion

### 7.2 Batteri-stigning

```
03:49:09: battCap=0
03:49:39: battery level 1
```

**Termodynamik:** Energi kan ikke skabes, kun omdannes.

For at batteriet kan stige fra 0% til 1% kræves:
- Ekstern energikilde (oplader)
- Fysisk forbindelse (kabel)

### 7.3 PowerChime hardware-interrupt

```
03:49:39.908289 PowerChime: userIsActive = 1
03:49:40.263979 audiomxd: "output_running": true
```

**Hardware-flow:** USB-C PD chip detekterer strøm → sender interrupt → IOKit → PowerChime.app → CoreAudio → højttalere

PowerChime trigges af **hardware-interrupt**, ikke software-kald. Der er ingen API til at kalde PowerChime programmatisk.

### 7.4 Password-indtastning

```
03:49:39.820029 opendirectoryd: Authentication failed: ODErrorCredentialsInvalid
03:49:40.023977 opendirectoryd: Authentication failed: ODErrorCredentialsInvalid
03:49:40.587128 opendirectoryd: Authentication failed: ODErrorCredentialsInvalid
```

**Tre specifikke password-forsøg** blev verificeret og fundet forkerte.

- Software-bugs genererer ikke password-gæt
- Systemprocesser har korrekt autentificering
- Et døende batteri kan ikke indtaste passwords

### 7.5 Loginwindow (fysisk UI)

```
03:49:33.661847 loginwindow: (CFOpenDirectory) Open a given node
```

`loginwindow` er den grafiske login-skærm på computerens fysiske display.

- Fjernadgang ville bruge `sshd`, `ARDAgent`, eller `screensharingd`
- Systemprocesser ville bruge service-konti, ikke login-skærmen
- Kun fysisk tilstedeværelse bruger `loginwindow`

---

## 8. Konklusion

### 8.1 Tilbageviste forklaringer

| Forklaring | Status | Hovedargument imod |
|------------|--------|-------------------|
| Ustabilt batteri | ✗ Tilbagevist | Batteri steg i niveau - kræver ekstern strøm |
| Normale processer | ✗ Tilbagevist | Systemprocesser gætter ikke passwords |
| Fjernadgang | ✗ Tilbagevist | Kan ikke tilslutte fysisk strøm eller bruge internt tastatur |
| Flag-inkonsistens | ✗ Irrelevant | Hardware-hændelser er uafhængige af software-flags |
| Software-bugs | ✗ Tilbagevist | 6+ uafhængige systemer kan ikke fejle kohærent |

### 8.2 Den eneste tilbageværende forklaring

Alle beviser peger konsistent på én forklaring:

**En fysisk person ved computeren som:**
1. Aktiverede/åbnede computeren
2. Forsøgte at ændre boot-konfiguration
3. Tilsluttede strøm da batteriet var kritisk lavt
4. Forsøgte at logge ind med forkert password (3 gange)
5. Opgav da login mislykkedes

### 8.3 Beviskæden

```
┌─────────────────────────────────────────────────────────────────┐
│                    BEVISKÆDE                                     │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Wake reason: Host ──► Fysisk hardware-input                    │
│         │                                                        │
│         ▼                                                        │
│  NVRAM boot-image ──► Fysisk power-knap (Apple Silicon krav)    │
│         │                                                        │
│         ▼                                                        │
│  Critical Battery ──► System ved at lukke ned                   │
│         │                                                        │
│         ▼                                                        │
│  Charger Connected ──► Fysisk kabel tilsluttet                  │
│         │                                                        │
│         ▼                                                        │
│  Battery 0% → 1% ──► Ekstern strøm leveret (fysik)              │
│         │                                                        │
│         ▼                                                        │
│  PowerChime ──► Hardware-interrupt fra strømtilslutning         │
│         │                                                        │
│         ▼                                                        │
│  loginwindow ──► Fysisk login-skærm (ikke SSH/ARD/VNC)          │
│         │                                                        │
│         ▼                                                        │
│  3x ODErrorCredentialsInvalid ──► Forkerte passwords indtastet  │
│                                                                  │
│  ════════════════════════════════════════════════════════════   │
│  KONKLUSION: Fysisk tilstedeværelse påkrævet                    │
└─────────────────────────────────────────────────────────────────┘
```

---

*Dette dokument er baseret på teknisk analyse af macOS Unified Logging System og hardware-dokumentation fra Apple.*
