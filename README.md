<div align="center">

<img src="assets/logo.svg" width="128" height="128" alt="The Eye and Mouse Extended icon">

# Eye and Mouse Extended

**A GNOME Shell extension that keeps the cursor easy to find**: an eye in the top panel
that follows the pointer, a mouse indicator that highlights clicks, pointer
animations that follow the pointer, always or only while <kbd>Ctrl</kbd> is held,
and a cat that runs after the cursor.<br>
Made for screen recordings, presentations, screen sharing and large monitors.

[![GNOME Shell 45–51](https://img.shields.io/badge/GNOME%20Shell-45%E2%80%9351-4a86cf?logo=gnome&logoColor=white)](#compatibility)
[![License: GPL-3.0](https://img.shields.io/badge/license-GPL--3.0-blue)](LICENSE)
![Platform: Linux](https://img.shields.io/badge/platform-Linux-informational)
![Sessions: Wayland and X11](https://img.shields.io/badge/sessions-Wayland%20%C2%B7%20X11-informational)
![Written in GJS](https://img.shields.io/badge/written%20in-GJS-f7df1e)
[![Translations: 4](https://img.shields.io/badge/translations-de%20%C2%B7%20fr%20%C2%B7%20nl%20%C2%B7%20ru-success)](#translations)
[![Support on Ko-fi](https://img.shields.io/badge/Ko--fi-support-ff5e5b?logo=kofi&logoColor=white)](https://ko-fi.com/alexeylovchikov)

[Installation](#installation) · [Settings](#settings) · [Compatibility](#compatibility) · [Translations](#translations) · [Support](#support)

</div>

![Demo: the mouse indicator is turned on from the menu of the eye, its shape, size and colors are changed in the settings, and clicks are highlighted](assets/promo_mouse_indicator.gif)

## Features

### Eye in the top panel

The eye watches the cursor wherever it goes. Choose one of seven shapes — a round eye,
an eye with lids, a cat eye, a pair of eyes, a cartoon eye, a lens or a crosshair —
and set its size, line thickness, margin and place in the panel.
The eye can also blink, blink on every click, widen its pupil when the cursor
comes close, and fall asleep when the mouse is idle.

### Mouse indicator

Turn the indicator on or off with the **Mouse indicator** switch in the menu of the eye.
A shape follows the cursor and changes color on left, middle and right clicks,
so viewers can see what you click. If you like, the eye takes the color of the indicator while it is on.

![Mouse indicator around the cursor](assets/screenshot1.png)

### Pointer trail

Hold <kbd>Ctrl</kbd> and move the mouse to point at something on the screen.
The trail can also be shown all the time, without <kbd>Ctrl</kbd>.
It works anywhere, even when the mouse indicator is off, and can be turned
on and off from the menu of the eye.

![Pointer line drawn while Ctrl is held](assets/screenshot2.png)

| Animation | What it does |
|---|---|
| Water ripples | Rings spread out behind the cursor, like a finger moving through water |
| Pointer line | A line follows the cursor and fades away, like a laser pointer |
| Comet tail | A tail of dots that shrink and disappear |
| Sparkles | Pieces scatter around the cursor and shrink |

The trail in action: a pointer line, then water ripples and sparkles with a ring shape.

![Demo: the pointer trail is turned on in the settings and the animation is switched from a pointer line to water ripples and to sparkles](assets/promo_pointer_tail.gif)

### Cat

A ginger cat lives on the desktop. It is off by default; turn it on with the **Cat**
switch in the menu of the eye.

- It runs after the cursor in twelve directions, sits down next to it, grooms itself and falls asleep.
- Click the cat and it swipes a paw, tumbles, rolls over or jumps.
- Hold the left button on the cat to pick it up by the scruff, carry it and throw it.
- Shake the cursor next to the cat, or throw it, and it runs away, sulks and avoids the cursor for a minute.
- Click the sad cat to pet it, and it stops avoiding the cursor.
- Click the head of the grooming cat to stroke it, and it purrs.
- Keep the cursor still next to the cat: it stalks the cursor and pounces when the cursor moves.
- While it sleeps, it twitches an ear at a cursor moving nearby, and stretches when it wakes up after a long nap.
- Throw the cat again while it sulks and it curls up and dozes, opening an eye while the cursor is over it. Click it to wake it up: it stretches and runs after the cursor again.

Only the body of the cat takes clicks; clicks next to it reach the window underneath.

![Demo: the cat is turned on in the settings, runs after the cursor, sits down next to it and grooms itself](assets/promo_cat.gif)

## Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/alexeylovchikov/eye-extended-shell-extension.git
   cd eye-extended-shell-extension
   ```

2. Build and install the extension with translations:

   ```bash
   ./scripts/install.sh
   ```

3. Log out and back in.
4. Enable the extension in the Extensions app or with:

   ```bash
   gnome-extensions enable eye-extended@als.kz
   ```

To update, pull the latest changes and repeat steps 2 and 3.

## Settings

To open the settings, do one of the following:

1. Click the eye and choose **Settings**. The menu also has the **Mouse indicator**, **Pointer trail** and **Cat** switches; the trail switch reminds you to hold <kbd>Ctrl</kbd> when the trail is set to appear only with it.
2. Open the Extensions app and click the gear next to **Eye and Mouse Extended**.
3. Run:

   ```bash
   gnome-extensions prefs eye-extended@als.kz
   ```

Changes apply immediately, without logging out. Every setting has a short explanation under its name.
The **Reset to defaults** button at the bottom of each tab returns all settings
of the extension to their default values after a confirmation.

### Eye tab

| Setting | Default | Description |
|---|---|---|
| Shape | Eyelid | **Round** draws an eyeball, **Eyelid** an eye with lids, **Cat eye** an eye with a vertical slit, **Pair of eyes** two round eyes side by side, **Cartoon** a big pupil with a highlight, **Lens** concentric rings like a camera, **Crosshair** a ring with ticks and a dot that aims at the cursor. |
| Place in the panel | Left | Part of the top panel the eye is placed in: **Left**, **Center** or **Right**. |
| Order in the panel | 1 | Order among the other icons in the same part of the panel, from −255 to 255. |
| Size | 18 | Eye height in pixels, from 8 to 64. The eye never grows taller than the panel. |
| Line thickness | 2.5 | Width of the eye outline in pixels. |
| Margin | 2 | Empty space on both sides of the eye in pixels. |
| Refresh interval (ms) | 80 | How often the eye checks the pointer position. Lower is smoother, higher uses less CPU. |

The **Behavior** group on the same tab. All four switches are off by default:

| Setting | Default | Description |
|---|---|---|
| Blink | Off | The eye blinks every 3 to 8 seconds. |
| Blink on click | Off | The eye blinks when a mouse button is pressed. While this is on, the eye checks the mouse at least every 30 ms. |
| Pupil reacts to the cursor | Off | The pupil grows as the cursor comes closer to the eye. |
| Fall asleep | Off | The eye half closes when the mouse has not moved for 30 seconds and opens when it moves again. |

**Lens** and **Crosshair** have no lids: when they blink or fall asleep, the ring or the dot shrinks instead.

### Mouse indicator tab

The indicator is turned on and off with the **Mouse indicator** switch in the menu of the eye.
It is off after you log in.

| Setting | Default | Description |
|---|---|---|
| Show the shape around the cursor | On | When it is off, only clicks are highlighted. |
| Shape | 1 | One of the 19 shapes from the [circle](eye-extended@als.kz/circle) folder. |
| Size | 60 | Shape size in pixels, from 1 to 500. |
| Opacity | 180 | From 1 (almost invisible) to 255 (fully opaque). |
| Refresh interval (ms) | 10 | How often the indicator follows the pointer and checks the mouse buttons. |
| Color | ![#99c1f1](https://img.shields.io/badge/-%2399c1f1-99c1f1) | Shape color when no button is pressed. |
| Color the eye | Off | The eye in the panel takes the color of the indicator while the indicator is on. |
| Highlight left / middle / right clicks | On | Recolors the shape and shows a short flash on click of that button. |
| Click colors | ![#f66151](https://img.shields.io/badge/-%23f66151-f66151) ![#f9f06b](https://img.shields.io/badge/-%23f9f06b-f9f06b) ![#8ff0a4](https://img.shields.io/badge/-%238ff0a4-8ff0a4) | Colors on left, middle and right click, in this order. |

### Pointer trail tab

| Setting | Default | Description |
|---|---|---|
| Enable | On | Draws the animation behind the pointer. The same switch is in the menu of the eye. |
| Show | While Ctrl is held | **While Ctrl is held** draws the trail only when <kbd>Ctrl</kbd> is pressed, **Always** draws it whenever the mouse moves. |
| Animation | Pointer line | **Water ripples**, **Pointer line**, **Comet tail** or **Sparkles**. |
| Shape | 0 | 0 draws a plain ring or dot, 1–19 use the mouse indicator shapes. Not used by **Pointer line**. |
| Size | 60 | Overall size of the effect in pixels. Every piece of the trail starts exactly as big as a mouse indicator of the same size: a ripple then spreads out, a comet dot shrinks away, and sparkles scatter up to this distance and shrink. |
| Line thickness | 15 | Ring outline for **Water ripples** and line width for **Pointer line**, in pixels. |
| Duration (ms) | 400 | How long each piece of the trail takes to fade away. |
| Color | ![#99c1f1](https://img.shields.io/badge/-%2399c1f1-99c1f1) | Trail color. |

### Cat tab

| Setting | Default | Description |
|---|---|---|
| Enable | Off | Shows the cat. The same switch is in the menu of the eye. |
| Size | 190 | Size of the cat in pixels, from 48 to 192. Its speed grows with it. |
| Distance to the cursor | 150 | How far from the cursor the cat stops and sits down, in pixels, from 0 to 500. With a small value the cursor ends up on the cat, and clicks go to the cat instead of the window. |

### Settings from the command line

All settings are stored in GSettings under `org.gnome.shell.extensions.eye-extended`.
You can read and change them from a terminal, for example:

```bash
gsettings --schemadir ~/.local/share/gnome-shell/extensions/eye-extended@als.kz/schemas \
    set org.gnome.shell.extensions.eye-extended water-ripple-effect 'ripples'
```

To reset all settings to their defaults, use the **Reset to defaults** button or run:

```bash
dconf reset -f /org/gnome/shell/extensions/eye-extended/
```

## Compatibility

| GNOME Shell | Version to use |
|---|---|
| 45–51 | current `master` |
| 40–44 | commit `5c136ff`, the last release before the switch to ES modules |

On Wayland, GNOME Shell does not see input sent to application windows, so the extension
polls the pointer and keyboard state instead. Clicks and <kbd>Ctrl</kbd> are detected
in application windows, in the shell UI and on X11.

If **Locate Pointer** is turned on in Settings → Accessibility, a single press of
<kbd>Ctrl</kbd> also shows the GNOME pointer animation.

## Translations

The settings are translated into German, French, Dutch and Russian; the files are in
[translations](translations). To add a language:

1. Copy `translations/EyeExtendedExtension.pot` to `translations/<language>.po`.
2. Translate the strings, for example in Poedit.
3. Run `./scripts/install.sh` to check the result and open a pull request.

## Support

If the extension is useful to you, you can support its development on
[Ko-fi](https://ko-fi.com/alexeylovchikov). The same link is at the bottom of the settings window.

## Credits

This is a fork of [Eye](https://extensions.gnome.org/extension/213/eye/) for GNOME Shell,
with contributions from everyone in the project history.

Useful documentation for GNOME Shell extension development:

- [GJS Guide: extensions](https://gjs.guide/extensions/)
- [Porting extensions to GNOME Shell 45](https://gjs.guide/extensions/upgrading/gnome-shell-45.html)

## License

[GPL-3.0](LICENSE)
