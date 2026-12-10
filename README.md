<p align="center">
  <img src="images/icon.png" width="96" alt="Quick Bench Check">
</p>

<h1 align="center">Quick Bench Check</h1>
<p align="center"><b>A portable Windows tool that checks a laptop or desktop at intake and handover, and produces a report of its condition.</b></p>

<p align="center">
  <a href="../../releases/latest"><img src="https://img.shields.io/github/v/release/mohama-mohamad/Quick-Bench-Check-releases?label=latest%20release&color=0E7C86"></a>
  <img src="https://img.shields.io/badge/platform-Windows%2010%20%2F%2011-12263F">
  <img src="https://img.shields.io/badge/install-portable%2C%20no%20setup-157F4B">
</p>

When a laptop comes in for repair, the technician needs to check the screen, keyboard, battery, camera and more *before* touching anything — so there's no argument later about what was already broken. Quick Bench Check puts every one of those checks in one window, on a USB stick, and ends with a signed, printable report of exactly what was found.

**This repository holds releases only.** It exists so the program can update itself and so you have a place to download it; the source stays with the developer.

## Download

Grab `QuickBenchCheck.exe` from **[the latest release](../../releases/latest)** and copy it to a USB stick. That's it — no installer, no .NET to download, nothing left behind on the customer's machine.

The program checks for a newer version on every start and updates itself silently. Every update is verified against a private signing key before it is ever installed — a file from anywhere else, or a tampered copy of this one, is rejected.

## What it checks

| | |
|---|---|
| ⌨️ **Keyboard** | Every key, with stuck and double-pressing keys flagged |
| 🖱️ **Mouse / touchpad** | Buttons, scroll, drag |
| 🖥️ **Screen** | Full-screen colours for dead pixels, plus the touch surface |
| 🔊 **Sound & camera** | Left/right speaker test, microphone level and recording, live camera preview |
| 🔋 **Battery & charger** | Wear, charge cycles, whether it actually charges |
| 💽 **Disks** | S.M.A.R.T./NVMe health |
| 🌡️ **Temperature** | Mainboard thermal sensor |
| 🔌 **Ports** | USB, headphone jack, video output, card reader |
| 🛡️ **Windows** | Problem drivers, drive encryption, activation |

## From intake to handover

Fill in the customer, the complaint and the device's condition once at intake, then run the tests. At handover, run the same checks again on the same device — the report shows both results side by side and flags anything that got worse.

| Dashboard | Intake |
|---|---|
| ![Dashboard](images/dashboard.png) | ![Intake](images/intake.png) |

| Keyboard and mouse | Screen and touch |
|---|---|
| ![Keyboard](images/keyboard.png) | ![Screen and touch](images/screen-touch.png) |

| Sound and camera | Hardware |
|---|---|
| ![Sound and camera](images/sound-camera.png) | ![Hardware](images/hardware.png) |

| Ports | About |
|---|---|
| ![Ports](images/ports.png) | ![About](images/about.png) |

### The report

A full handover report: the intake details, the device's specs, and every test compared between intake and now.

![Report](images/report.png)

## Good to know

- Runs on Windows 10 (1903+) and Windows 11. Needs administrator rights to read disk health.
- Everything — the report, the intake record, photos — stays on the USB stick next to the program. Nothing is uploaded anywhere.
- The intake record holds the customer's name and phone number **unencrypted**; look after the stick.
- Temperature is an approximate mainboard reading, not every device reports one.
- Not code-signed, so Windows SmartScreen may warn on first run.

## Developer

[Mohamad Mohamad](https://www.mmouhamad.com/)
