# Aero Snap and Peek

| Aero Snap | Aero Peek |
|:---:|:---:|
| [![Glass outline with diagonal reflections](screenshots/aero-snap.png)](screenshots/aero-snap.png) | [![Overlapping glass outlines on the desktop](screenshots/aero-peek.png)](screenshots/aero-peek.png) |

The iconic Aero Snap and Peek have returned to Windows 11!
Faithful to the original with some tasteful edits for the modern era, this mod recreates
the memories of "Your PC, Simplified" but in glorious 1440p and 280 Hz (or more)!

Improvements include:
- a higher fidelity Aero reflection texture
- smoother window frame corners
- customizable hover dwell and fade times

## Installation

Install [Windhawk](https://windhawk.net/). While the catalog submission is pending, open **Create a new mod**, replace the template with the contents of [aero-snap-and-peek.wh.cpp](aero-snap-and-peek.wh.cpp), and select **Compile mod**. Disable the local copy before installing a catalog version.

## Settings

Snap and Peek can be enabled independently. Both start enabled. Reflection opacity defaults to 25%. Screen size-based scaling uses the monitor dimensions when available. Screen resolution-based and manual scaling are also available.

Snap expansion, moves between layouts and dismissal each take 200 ms. The border appears immediately as the glass fades in. Under **Advanced settings**, choose **Five-sample motion blur**, **Softened edges** or **Sharp edges**. On a high-refresh display, try **Softened edges** if the moving outline looks too faint.

Peek starts after 350 ms in the hot corner. Its default fade-in and fade-out times are 260 ms and 220 ms.

## Compatibility

Disable **Disable acrylic Snap preview** and **Aero Peek on "Show desktop"
button hover** before enabling the corresponding features here. Running
two mods on the same preview or hot corner can cause conflicts.

[QCQ171-C's Snap mod](https://windhawk.net/mods/disable-acrylic-snap-preview)
restores the Windows 10 animation. This mod builds a rounded, reflective
frame inside DWM and shares its reflection settings with desktop Peek.
[m417z's Peek mod](https://windhawk.net/mods/taskbar-show-desktop-button-aero-peek)
enables native Peek on hover. Here Explorer draws the glass outlines and
crossfades the desktop over your windows.

The two effects share a desktop-aligned reflection pattern, monitor sizing
and opacity. Keeping the renderer together makes the glass match when
switching between Snap and Peek. Adding it to both existing mods would
duplicate the renderer and introduce graphics resources and custom
animation paths into mods built around simpler native effects.

The [reflection gradient](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/blob/main/Themes/Windows7/ThemeResources/AeroPeek.png)
is built into the mod. No extra glass software is required.

## Aero Peek notes

Aero Peek uses its own hot corner, even when Windows hides the Show desktop
button. To show the native button as well, right-click
an empty area of the taskbar, select **Taskbar settings**, expand
**Taskbar behaviors**, and check **Select the far corner of the taskbar
to show the desktop**.

With Aero Peek enabled, click anywhere in the far-right hot corner to
toggle the desktop immediately, even before the hover delay expires.
Clicking during Peek keeps the desktop visible while the outlines fade
at the configured Aero Peek fade-out duration.
For a temporary preview, hover without clicking and move away to return.
Disabling Aero Peek leaves clicks to the [Windows taskbar setting](https://support.microsoft.com/en-us/windows/experience/personalization/customize-the-taskbar-in-windows).

The default crossfade uses a snapshot of the wallpaper and desktop icons.
Live wallpapers and widgets may disappear during Peek. For those desktops,
try **Advanced settings > Use native desktop during Aero Peek**. Windows
then handles the desktop transition while the glass outlines still fade.

## Aero Snap notes

**Required for Snap**: In Windhawk, open **Settings > Advanced settings >
More advanced settings > Process inclusion list**. Add `dwm.exe` on its
own line and save. Windhawk excludes Desktop Window Manager by default.
Peek alone does not require this step.

Snap prepares about 48 MB of graphics data in Desktop Window Manager at
startup so the first drag can animate immediately. Peek briefly uses two
32-bit desktop-sized bitmaps during its standard crossfade setup. On two
side-by-side 4K screens that is about 133 MB before GPU allocations.

Snap uses the build profiles from [Disable acrylic Snap preview](https://windhawk.net/mods/disable-acrylic-snap-preview)
for Windows 11 builds 22000, 22621, 22631, 26100, 26200 and 26300.
Only build 26200 has been tested with this renderer. If the build is
unknown or required uDWM symbols are missing, Snap stays inactive.

Open **Settings → System → Multitasking** and expand **Snap windows**.
The Windows option **When I drag a window, let me snap it without dragging
all the way to the screen edge** allows early activation. Turn it off if
you prefer to drag all the way to the edge. Windows controls this setting
and offers no distance slider here. Aero Snap and Peek leaves it unchanged.
The ripple follows the original Windows notification position.

[Microsoft's Snap settings guide](https://support.microsoft.com/en-gb/windows/experience/snap-your-windows)

## Version 1.0

Tested on Windows 11 x64 build 26200.10251. The other listed profiles were checked with simulated symbol availability. Snap depends on private uDWM interfaces that can change with Windows updates. If Snap stops working, report the Windows build, display scaling and steps to reproduce in [Issues](https://github.com/stephenrblake/aero-snap-and-peek/issues).

## Credits and license

Snap adapts [Disable acrylic Snap preview 1.0](https://github.com/ramensoftware/windhawk-mods/blob/9f5c91dcf00f1442691f5db43d4b846835da8134/mods/disable-acrylic-snap-preview.wh.cpp) by QCQ171-C. The Peek implementation uses m417z's [Show desktop hover mod](https://github.com/ramensoftware/windhawk-mods/blob/9f5c91dcf00f1442691f5db43d4b846835da8134/mods/taskbar-show-desktop-button-aero-peek.wh.cpp) as a reference for native Peek. The gradient was measured from the Windows 7 theme's [AeroPeek.png](https://github.com/ramensoftware/windows-11-taskbar-styling-guide/blob/main/Themes/Windows7/ThemeResources/AeroPeek.png).

The mod source is distributed under the [Mozilla Public License 2.0](LICENSE).
