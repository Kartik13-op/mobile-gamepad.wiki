# Installation

This guide explains how to install TouchKeys on Windows.

## Requirements

Before starting, make sure you have:

- A Windows PC
- A phone with a modern browser
- A Wi-Fi network or LAN accessible by both devices
- Administrator permissions for installing the virtual controller driver

The phone and PC must be connected to the same network.

## Install TouchKeys

1. Download or clone the repository.
2. Open the project folder.
3. Right-click `setup.ps1`.
4. Select **Run with PowerShell**.

If Windows blocks the script, open PowerShell in the project folder and run:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\setup.ps1
```

The setup process will:

- Install the included Python Manager package
- Install Python 3.12
- Create the project-local `.venv` environment
- Install the dependencies from `requirements.txt`
- Open the ViGEmBus installer
- Create a TouchKeys desktop shortcut

## Install ViGEmBus

ViGEmBus allows Windows to expose the virtual Xbox controller used by TouchKeys.

When the ViGEmBus installer appears:

1. Approve the Windows administrator prompt.
2. Complete the driver installation.
3. Return to the TouchKeys setup process.

The virtual controller may not appear until a phone connects and sends its first input.

## Start the Application

After setup finishes, start TouchKeys using either:

- The desktop shortcut, or
- `TouchKeys.exe` in the project folder

A terminal window is expected. It displays server and connection messages that can help diagnose problems.

The monitor interface should display a local network URL similar to:

```text
http://192.168.1.20:8000
```

Open this address on your phone. The monitor also provides a QR code for the address.

## Firewall Access

If the phone cannot connect, allow TouchKeys or Python through Windows Firewall on a private network.

Do not enable public internet access unless you understand the security implications.

## Project Files Needed

The installation folder should contain:

```text
TouchKeys/
├── TouchKeys.exe
├── backend/
├── controller/
├── installers/
├── static/
├── templates/
└── setup.ps1
```

TouchKeys is not a fully self-contained executable. The launcher requires the project files and the local `.venv` environment.