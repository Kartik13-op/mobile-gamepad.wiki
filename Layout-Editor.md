# Layout Editor

TouchKeys includes a browser-based layout editor for creating custom phone controller interfaces.

## Layout Features

The editor supports:

- Multiple layout pages
- Adding controls
- Moving controls
- Resizing controls
- Renaming controls
- Duplicating controls
- Deleting controls
- Undo and redo
- Importing layouts
- Exporting layouts

Supported control types include:

- Buttons
- Analog sticks
- Triggers
- Sliders
- Touchpads
- Keyboard controls

## Layout Storage

The active layout is stored in:

```text
layout.json
```

A backup may be created before a layout is written:

```text
layout.json.bak
```

Application settings are stored in:

```text
settings.json
```

These files are read from the project directory.

## Creating a Custom Layout

1. Open the TouchKeys monitor on the PC.
2. Open the layout editor.
3. Select an existing layout or create a new page.
4. Add the required controls.
5. Move and resize the controls for your phone.
6. Configure each control’s input binding.
7. Save the layout.
8. Open or refresh the controller page on the phone.

Use separate pages when you need different layouts for different games or applications.

## Choosing Bindings

Use controller bindings for games that support XInput.

Use keyboard bindings when a game expects keyboard keys.

Use mouse or touchpad controls for applications that require cursor input.

A control will only work correctly if its binding matches the input type accepted by the target game or application.

## Import and Export

Use export to back up a layout or share it with another installation.

Use import to restore a layout.

Keep a backup of `layout.json` before making major changes.