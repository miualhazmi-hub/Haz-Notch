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
- **Shelf & clipboard**: drop files, or images straight from a browser, onto the notch, then drag
  copies of them out into another folder or app (an item leaves the shelf once it is dropped). Next to it is a text clipboard history; click an entry to copy it again.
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
- The icon at its top right opens quick settings that apply instantly. They replace the same settings in
  Windhawk until you change those there.
- Over full screen apps the notch can stay, shrink to a thin line, or hide. Exclusive full screen games
  cannot be covered by any window, including this one.
- The interface is available in English and Indonesian.

## Good to know
- **Screenshots**: the glass materials read the screen behind the notch, so the notch is left out of
  screenshots and recordings. Set *Glass source* to *Wallpaper only* if you want it to be visible.
- **Network**: when you drop a link or a web image on the shelf, the notch downloads whatever that `http` or
  `https` address points to (a picture, a page or any other file) and keeps it in the shelf, marked as
  downloaded from the internet. Nothing else goes online, and there is no telemetry. Turn off *Download
  dropped links* to block this; files and images that the browser hands over itself still work.
- **Your data**: tasks, the shelf and its copies of web files are kept in Windhawk's storage for this mod,
  separately for each Windows account, and are deleted when you remove the mod. The clipboard history is not
  kept after a restart unless you turn that on; it is then encrypted for your account. Entries that a
  password manager marks as private are skipped.
- The notch runs in its own process, not inside explorer.exe, so it also works with other shells.

## How it differs from similar mods
[Dynamic Island for Windows](https://windhawk.net/mods/dynamic-island-for-windows) and
[Mac Island & Dock](https://windhawk.net/mods/mac-island-dock) also put an island at the top of the screen, and both
do much more: weather, lyrics, notifications, a dock. Choose Haz-Notch for its glass, which bends the live screen
behind it on the graphics card, for a shelf that takes images straight from web pages, and for prayer times.
The glass has a cost: it uses the GPU, and it keeps the notch out of screenshots.

## Credits
- The glass optics follow [Rusty Files](https://github.com/gelenmedya/rustyfiles) (HyperGlass) and
  [amazing-glass](https://github.com/tomacco/amazing-glass), both MIT.
- Full screen handling was informed by [Dynamic Island for Windows](https://github.com/devcode90) by
  Himanshu, MIT.
- The feel of the notch is inspired by Nusa. Haz-Notch is not affiliated with it.
- Prayer times use the [praytimes.org](https://praytimes.org) method.

## License
[MIT](LICENSE)
