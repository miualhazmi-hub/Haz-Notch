[Bahasa Indonesia](README.id.md)

# Haz-Notch

A living notch at the top of your screen. It stays out of the way until you point at it, then opens
smoothly into music controls, a file shelf, tasks, Bluetooth and a hardware monitor.

![Music page](images/music.png)

## Install
1. Install [Windhawk](https://windhawk.net) (tested with 1.7.3 on Windows 11).
2. In Windhawk choose **Create a New Mod**, replace the code with
   [haz-notch.wh.cpp](haz-notch.wh.cpp) and press **Compile Mod**.
3. The notch appears at the top of your main monitor. Settings are on the mod's **Settings** tab.

On Windows 10 the glass materials use the wallpaper instead of the live screen, because Windows 10 cannot
capture the screen without drawing a yellow border. Windows 10 has not been tested yet; reports are welcome.

## Pages
- **Music**: album art, title, progress (click to seek), previous / play / next. Works with any app
  that appears in the Windows media controls. The equalizer moves with the sound that is playing.
- **Shelf & clipboard**: drop files, or images straight from a browser, onto the notch, then drag them
  out into another folder or app. Next to it is a text clipboard history; click an entry to copy it again.
- **Tasks & pomodoro**: today's tasks (type "Meeting 13:30" to get a reminder) and a focus timer.
- **Bluetooth**: your paired devices with their status and battery. Audio devices can be connected and
  disconnected from the notch, and a short notification appears when a device connects or drops.
- **Hardware**: CPU, GPU, RAM, disk, network and battery, updated every second.
- **Prayer times** (optional): Islamic prayer times calculated on your PC, with a countdown, a reminder
  and an automatic music pause. Add `prayer` to the list of pages to turn it on.

![Shelf and clipboard](images/shelf.png)
![Hardware monitor](images/hardware.png)

## Robot eyes
On an empty desktop, with no music playing, the closed notch shows a pair of robot eyes that blink, follow
the cursor and fall asleep when the PC is idle. Every 10 minutes (adjustable) the robot pops out to wave.
It does not wave during music, a pomodoro or full screen apps.

![Robot waving](images/robot.png)

## Look
- **Shapes**: Notch (attached to the edge), Island (floating pill) or Line (a thin line when idle).
- **Materials**: Solid, Glass, HyperGlass (clear glass that bends what is behind it), Acrylic, Album color.
- **Greeting**: when Windows starts, the notch writes "hello", or your own text, by hand.

![Materials and quick settings](images/settings.png)

## Using it
- Point at the notch to open it. Click the icons at its top left, or scroll, to change pages.
- The icon at its top right opens quick settings that apply instantly.
- Over full screen apps the notch can stay, shrink to a thin line, or hide. Exclusive full screen games
  cannot be covered by any window, including this one.
- The interface is available in English and Indonesian.

## Good to know
- **Screenshots**: the glass materials read the screen behind the notch, so the notch is left out of
  screenshots and recordings. Set *Glass source* to *Wallpaper only* if you want it to be visible.
- **Privacy**: nothing is sent anywhere and there is no telemetry. The only network access is
  downloading an image when you drag one from a web page onto the shelf. Clipboard entries that a password
  manager marks as private are skipped, and the history is not kept after a restart unless you turn that on.
- The notch runs in its own process, not inside explorer.exe, so it also works with other shells.

## Credits
- The glass optics follow [Rusty Files](https://github.com/gelenmedya/rustyfiles) (HyperGlass) and
  [amazing-glass](https://github.com/tomacco/amazing-glass), both MIT.
- Full screen handling was informed by [Dynamic Island for Windows](https://github.com/devcode90) by
  Himanshu, MIT.
- The feel of the notch is inspired by Nusa. Haz-Notch is not affiliated with it.
- Prayer times use the [praytimes.org](https://praytimes.org) method.

## License
[MIT](LICENSE)
