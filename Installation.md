# Installation

TouchKeys is designed to work on a Windows PC and a phone or tablet connected to the same local Wi‑Fi network. You do not need to install an app on the phone — just open the page in a browser.

## Before you begin

- Windows 10 or Windows 11 (64-bit)
- A phone/tablet connected to the same Wi‑Fi network as the PC
- A modern browser such as Chrome, Edge, Safari, Firefox, or Brave
- Administrator privileges for the one-time ViGEmBus installation

## Recommended setup: standalone executable

This is the fastest option for regular users.

1. Download `TouchKeys.exe` from the latest GitHub release.
2. Place it in a new folder on your PC.
3. Install the ViGEmBus driver as Administrator.
   - The installer is included in the source ZIP under `installers\`
   - It may also be provided as a separate release asset
4. Launch `TouchKeys.exe`
5. If Windows Firewall asks for access, allow it on Private networks
6. On the screen that appears, look for the local address such as:
   `http://192.168.1.20:8000`
7. Open that URL on your phone, or scan the QR code shown on the PC screen
8. Connect both devices to the same Wi‑Fi network and the controller page should load

The standalone EXE includes Python, the app code, templates, static files, and required dependencies. You do not need to create or activate a Python virtual environment for this option.

## Alternative setup: source package

Use this option if you want to inspect, run, or modify the source code.

1. Download and extract the source ZIP
2. Open PowerShell in the project folder
3. Run:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\setup.ps1