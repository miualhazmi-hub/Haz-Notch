# Changelog

## 1.0
First version for the Windhawk collection. The numbering starts again here: 1.0 is newer than 2.2.0.

- New setting *Download dropped links*, to stop the shelf from downloading links and web images.
- Tasks, the shelf, the clipboard history and quick settings are now separate for each Windows account.
- A saved clipboard history is encrypted for your account.
- The shelf keeps its copies in Windhawk's storage, so they are removed together with the mod.
- Dragging a file out of the shelf now always copies it. Before, it could move the original.
- Web pages dropped on the shelf are saved as `.html`.
- The notch closes faster when it is updated or turned off.
- Alt+F4 no longer closes the notch while you type a task.

After updating from 2.2.0, tasks, shelf entries and quick settings start empty. Files that the shelf saved
before are still in `%LOCALAPPDATA%\HazNotch\Shelf`; that folder is no longer used and can be deleted.

## 2.2.0
First public release, on GitHub only.

- English and Indonesian interface.
- Prayer times are optional, can use the time zone of the PC (daylight saving time included), and handle
  places far from the equator.
- "Clear all" for the clipboard history. Very long text is no longer cut short.
- Files taken from the web are marked as downloaded, so Windows applies its usual safety checks.
- Fixed a crash when the size, resolution or scaling changed with live glass.
- Fixed the notch sometimes not coming back after an update, and the chance of two notches running.
- Fixed old prayer reminders arriving after the PC wakes from sleep.
- Fixed the startup greeting being skipped with Fast Startup.
- Lower GPU use before Windows 11 24H2.
