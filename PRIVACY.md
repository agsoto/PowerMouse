# PowerMouse privacy policy

Effective December 19, 2026 · PowerMouse 1.0.0 for Windows

PowerMouse processes data on your PC. It requires no account and sends no telemetry, crash reports, or other data off your device. The PowerMouse contributors receive no information from the app.

## Keyboard and screen access

While running, PowerMouse uses a Windows keyboard hook to recognize shortcuts, pointer commands, and Mouse Hints codes across applications. It does not keep a history of your keystrokes or the text you type.

Mouse Hints is enabled by default. When you invoke it (by default, **Ctrl + Shift + Space**), PowerMouse looks for targets in the active window so you can move the pointer or click by typing a code.

- Windows UI Automation provides control names, types, states, and positions.
- Windows optical character recognition (OCR) reads text from an in-memory capture of the screen area occupied by the window. This can include private text and anything overlapping that area.

PowerMouse does not save the image. Ordinary hint sessions use control names and recognized text in memory. You can turn off **Enable Mouse Hints** in settings and still use keyboard pointer control.

## Local files and retention

PowerMouse writes the following files under `%LOCALAPPDATA%\PowerMouse` for your Windows account. They are readable text files. Review them and remove private information before sharing them.

**Settings** — `settings.json` contains profile names, key bindings, pointer preferences, and startup and Mouse Hints options. PowerMouse updates it when you save changes. It may preserve malformed settings as `settings.json.invalid-*`. These files have no automatic expiration.

**Logs** — `Logs\<version>\Log_YYYY-MM-DD.log` helps diagnose problems. Entries can include timestamps, app and runtime versions, process and thread IDs, startup and settings changes, profile counts, and the settings path, which may reveal your Windows username. Mouse Hints logs target counts, detection time, OCR use, and warnings. Errors can include exception messages, file paths, and stack traces. Debug builds can also log profile names.

At startup, PowerMouse tries to keep only the 14 most recently modified logs for the running version. It also keeps up to two other version folders, favoring those most recently modified. Files can remain longer if cleanup fails or you stop running the app.

**Optional inspection** — Running `PowerMouse.exe --inspect-hints` with Mouse Hints enabled can write `Diagnostics\hints.json`. It can contain **control names and recognized screen text**, target positions, hint codes, the window handle and bounds, timing, and diagnostics. The regular shortcut does not create this file. It remains until you delete it or a subsequent successful inspection overwrites it.

## Administrator access and startup

Running as administrator lets PowerMouse interact with elevated applications. The same local processing and storage rules apply. **Start with Windows** stores the executable path in the `PowerMouse` value under `HKEY_CURRENT_USER\Software\Microsoft\Windows\CurrentVersion\Run`. If **Always run as administrator** is also enabled, PowerMouse uses a scheduled task instead. The task, named `PowerMouse Startup <SID>`, uses your Windows security identifier and the executable path to launch at sign-in with elevated permissions.

To remove the startup registration, turn off **Start with Windows**. To stop automatic elevation, turn off **Always run as administrator** while elevated, then exit and relaunch.

## Uninstalling and deleting data

The Windows installer preserves your data folder across upgrades, reinstalls, and uninstall. Uninstall removes startup entries that point to that installation.

To delete local data, exit PowerMouse from the system tray, then open `%LOCALAPPDATA%\PowerMouse` in File Explorer. Delete individual logs or the inspection file, or delete the entire folder to remove all settings and diagnostics. You can do this after uninstalling. If you run PowerMouse again without saved settings, it starts with defaults.

For privacy questions, use [PowerMouse Issues](https://github.com/agsoto/PowerMouse/issues). Issues are public. Please leave out private data.
