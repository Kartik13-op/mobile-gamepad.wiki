# Using TouchKeys

## Start the Server

Start TouchKeys from the desktop shortcut or by opening `TouchKeys.exe`.

The PC monitor opens the server and displays the network address that phones can use.

The default server port is:

```text
8000
```

## Connect a Phone

1. Connect the phone and PC to the same Wi-Fi network.
2. Start TouchKeys on the PC.
3. Find the LAN address in the monitor window.
4. Open the address on the phone.

For example:

```text
http://192.168.1.20:8000
```

You can also scan the QR code shown by the monitor.

The phone uses the root page:

```text
/
```

The PC monitor uses:

```text
/monitor
```

## Use a Controller Layout

After connecting, select a layout page on the phone.

Layouts can contain:

- Standard buttons
- D-pads
- Analog sticks
- Triggers
- Sliders
- Touchpads
- Keyboard controls
- Mouse controls

TouchKeys sends input to Windows as an Xbox controller, keyboard input, or mouse input depending on the selected control.

## PC Monitor

The monitor provides:

- Connection status
- Connected controller clients
- Controller slot assignments
- QR code connection information
- Layout management
- Diagnostics
- Browser gamepad testing

Up to four controller clients can be assigned controller slots numbered `0` through `3`.

A monitor-only connection does not consume a controller slot.

## Verify the Virtual Controller

To check whether Windows detects the virtual controller:

1. Press `Windows + R`.
2. Enter:

```text
joy.cpl
```

3. Press Enter.
4. Look for the TouchKeys virtual controller.

A virtual controller is normally created after a controller client connects and sends input.

## Keyboard and Mouse Mode

Layouts may include keyboard controls using `key_*` bindings.

Touchpad controls can support:

- Cursor movement
- Scrolling
- Left-click
- Right-click

The game or application must accept the selected input type. Some games only accept XInput, keyboard input, or mouse input.