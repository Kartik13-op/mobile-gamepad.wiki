# Troubleshooting

## The Desktop Shortcut Does Nothing

Run setup again and confirm that the project contains:

```text
.venv\Scripts\python.exe
```

You can also start the setup script manually:

```powershell
Set-ExecutionPolicy -Scope Process Bypass
.\setup.ps1
```

## The Phone Cannot Connect

Check the following:

1. The phone and PC are on the same Wi-Fi or LAN.
2. The phone is using the displayed LAN address rather than `localhost`.
3. TouchKeys is running.
4. Windows Firewall allows TouchKeys or Python on a private network.
5. The correct port is being used.

The default port is:

```text
8000
```

Do not use `127.0.0.1` or `localhost` on the phone. Those addresses refer to the phone itself.

## No Virtual Controller Appears

Make sure that:

- ViGEmBus was installed successfully.
- The phone is connected.
- The controller page has sent input.
- The application is running with the expected permissions.

To check Windows controller devices, open:

```text
joy.cpl
```

A virtual controller is created when a controller client sends its first input.

## Input Does Not Reach the Game

Check that:

- The layout uses the correct binding.
- The game supports XInput, keyboard, or mouse input as selected.
- The correct controller slot is assigned.
- The game is not blocking virtual or simulated input.
- The game was restarted after connecting the controller.

Compatibility with every game, launcher, and anti-cheat system is not guaranteed.

## The QR Code Is Blank

The QR image is requested from an external QR service. If that service is unavailable, copy the displayed LAN URL and enter it manually on the phone.

## A Controller Remains After a Crash

TouchKeys attempts to release and reset devices during normal shutdown. Crash recovery is not automatic.

Restart TouchKeys and check `joy.cpl`. If necessary, disconnect the phone and restart the application before reconnecting.

## Connection Drops Frequently

Try the following:

- Move the phone closer to the Wi-Fi router.
- Avoid switching between Wi-Fi and mobile data.
- Keep the phone screen awake while playing.
- Check whether the PC is connected to a guest network.
- Confirm that the router allows devices on the same network to communicate.

## Security Warning

TouchKeys has no authentication and uses HTTP/WebSocket by default. Only use it on a trusted local network and do not forward port `8000` to the internet.