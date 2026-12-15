# Slick Taskbar Animations

Give your taskbar a little more life. Glide over your icons to see a dock-style wave of zoom, then pause to let the nearest icon bounce. Shape the motion until it feels just right for your desktop.

## What you can do

- **Tune the wave** with the animation curve, maximum scale, effect radius, spacing, and smoothing settings.
- **Set the rhythm** with the focus duration and bounce delay, or switch off the bounce entirely.
- **Center Start between apps** and let the mod refresh the arrangement as the taskbar changes.
- **Give icons room to grow** with an overlay that draws enlarged icons beyond their button edges while your windows stay in place.
- **Choose which buttons animate** and adjust the animation for taskbars at the top of the screen or taskbars showing window labels.

## Requirements

You'll need Windows 11 on a 64-bit system and [Windhawk](https://windhawk.net/). This mod is in beta, so its behavior can vary with Windows versions and other taskbar customizations.

## Install from source

1. Open Windhawk and create a new mod.
2. Open [slick-taskbar-animations.cpp](slick-taskbar-animations.cpp) and copy its contents into the Windhawk editor.
3. Click **Compile Mod**, then open the mod's settings to make it your own.
4. Hover over the taskbar once to initialize the centered Start layout when that option is enabled.

## Make it yours

Start with **Maximum scale**, **Effect radius**, and **Spacing sensitivity** to shape the wave. Use **Smoothing (Lerp speed)** to choose how quickly icons respond. Adjust **Bounce start delay** or enable **Disable bounce effect** to change what happens when the pointer rests.

**Exclude system buttons** accepts these values:

| Value | Animated buttons |
| --- | --- |
| `0` | All buttons |
| `1` | All except Start |
| `2` | Apps and Start |
| `3` | Apps only |

**Draw overflowing icons above the taskbar** is enabled by default. **Keep enlarged icons inside taskbar buttons** limits zoom and upward bounce when used without the overlay. **Center Start between apps** is enabled by default. If your taskbar shows window titles, try **Taskbar Labels Compatibility**.

The mod uses the ID `slick-taskbar-animations`. Windhawk may treat it as a separate mod from another taskbar animation mod, with its own settings.

## Source and license

Explore the [source code](slick-taskbar-animations.cpp) to see how the animation works. This repository is distributed under the [MIT License](../LICENSE).
