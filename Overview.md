# TouchKeys

TouchKeys turns your phone into a wireless controller, keyboard, or mouse for a Windows PC.

The project runs a web-based controller on your phone while the PC hosts the application server. Both devices communicate over the same local network.

## Features

- Xbox 360/XInput controller emulation
- Up to four simultaneous controller clients
- Phone-based buttons, D-pad, analog sticks, triggers, sliders, and touchpads
- Keyboard and mouse controls
- Custom layouts and multiple layout pages
- Layout editor with undo, redo, import, and export
- QR code connection support
- Desktop monitor with connected-client information
- Browser gamepad tester
- WebSocket heartbeat and reconnect handling

## Requirements

- Windows PC
- Phone with a modern web browser
- Phone and PC connected to the same Wi-Fi or LAN
- Administrator approval for the one-time ViGEmBus installation

## Quick Start

1. Download or clone the repository.
2. Run `setup.ps1` with PowerShell.
3. Complete the Python and ViGEmBus installation steps.
4. Start TouchKeys using the desktop shortcut or `TouchKeys.exe`.
5. Open the displayed LAN address on your phone.
6. Select or customize a controller layout.
7. Start playing.

See [[Installation]] for detailed setup instructions and [[Using-TouchKeys]] for connection and gameplay instructions.

## Important Security Note

TouchKeys is designed for use on a trusted local network.

The server:

- Binds to `0.0.0.0:8000`
- Does not require authentication
- Uses HTTP and WebSocket connections by default
- Does not provide TLS encryption

Do not expose the server directly to the public internet.

## Project Status

Implemented:

- XInput controller emulation
- Multiple controllers
- Custom layouts
- Keyboard and mouse input
- Desktop monitor
- Controller testing tools

Planned:

- Live screen streaming
- Standalone production-level executable distribution

## License

TouchKeys is released under the [MIT License](https://github.com/Kartik13-op/mobile-gamepad/blob/main/LICENSE).