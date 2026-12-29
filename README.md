<p align="center"><img src=".github/header.svg" alt="blood-frameless: Windows without the title bar of the system" width="100%"></p>

# blood-frameless

[![CI](https://github.com/msalexms/blood-frameless/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-frameless/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-frameless?color=d3202f)](https://github.com/msalexms/blood-frameless/releases) ![Blood 0.0.26](https://img.shields.io/badge/Blood-0.0.26-d3202f) ![Platforms](https://img.shields.io/badge/platform-Windows%20%7C%20Linux-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**Windows without the title bar of the system, for [Blood](https://github.com/anomalyco/blood) programs that draw their own.**

The window keeps all the rest: its shadow, its edges to resize it, snapping, and the animations of minimizing and maximizing. All it needs is the window's `HWND` or, on Linux, its number in the X server, so it is for the windows of any toolkit.

Blood's own `ui` can also do it on Windows since 0.0.26, with `unified_toolbar: true` in `ui.SurfaceMode.Standard`. It draws the three buttons itself, and the top 36 points move the window. This library is for buttons that you draw, for choosing which parts move the window, and for Linux. Don't use both on the same window.

## Features

- The inside becomes the whole window; the shadow and animations of the system stay.
- Parts of the top that move the window, maximize it with a double click and open its menu with the right button, done by Windows or by the window manager.
- Edges that still resize it.
- Minimize and maximize for your own buttons.
- The title bar of the system can be given back.
- No global state.

## Install

Requires Blood 0.0.26. With Blood 0.0.23, use [`v0.2.1`](https://github.com/msalexms/blood-frameless/tree/v0.2.1); with Blood 0.0.19, [`v0.2.0`](https://github.com/msalexms/blood-frameless/tree/v0.2.0). Those two only work as a package of your workspace: Blood refuses them as a `.Git` dependency. Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep {
        name: "frameless",
        source: .Git { url: "https://github.com/msalexms/blood-frameless", tag: "v0.2.3" },
        allow_ffi: true,
        allow_callbacks: ["blood_frameless_proc"],
    },
]
```

Then `blood pkg lock`. Provide `frameless.FrameSys` in `main`.

## Quick start

```blood
namespace viewer

const BAR: i32 = 38
const BUTTONS: i32 = 138

/// When the window opens. `None`: leave the title bar of the system, and don't draw yours.
fn dress(window: u64, width: i32) -> Option<frameless.Frame> needs { frameless.FrameSys } {
    let .Some(frame) = frameless.Frame.take(window) else { return .None }
    // The top moves the window, but for the buttons at its right, which the program draws.
    frame.caption(BAR, [(0, width - BUTTONS)])
    .Some(move frame)
}
```

Call `caption` again when the window changes size, and `turn` in each turn of the program's loop. [dress.blood](examples/dress/dress.blood) is a whole program for Linux.

## Guide

On Windows the functions run on the thread that made the window. Sizes are pixels: multiply by the scale of the window if your toolkit measures in points.

Your program gets no clicks in the parts given to `caption`, and gets them everywhere else.

### How it works

**Windows.** `take` adds a procedure of its own to the window with `SetWindowSubclass`, which leaves the toolkit's in place. It answers `WM_NCCALCSIZE`, so that the inside is the whole window; `WM_NCHITTEST`, for the edges and the parts of `caption`; and `WM_NCACTIVATE`, so that the old bar isn't painted. What it needs to know is kept as properties of the window. A window that covers the screen, without `WS_CAPTION`, is left alone.

**Linux.** `take` opens a connection of its own to the X server and asks the window manager for no decorations with `_MOTIF_WM_HINTS`. Windows inside yours that can't be seen take the presses on the edges and on the parts of `caption`. `turn` reads them and hands the movement over to the window manager with `_NET_WM_MOVERESIZE`, as the [Extended Window Manager Hints](https://specifications.freedesktop.org/wm-spec/latest/) say, so snapping and the keys of the desktop work as in any window.

## API

| API | What it does |
| --- | --- |
| `Frame.take(window)` | Takes the title bar away. `None` when the system refuses |
| `caption(height, spans)` | Which parts of the first `height` pixels act as a title bar, each from a pixel to another |
| `edges(pixels)` | How much of each edge resizes the window on Linux; 6 until it is told |
| `turn()` | On Linux, does what was asked for with the mouse. On Windows it does nothing |
| `minimize()`, `toggle_maximized()`, `is_maximized()` | For the buttons of the program |
| `give_back()` | Puts the title bar of the system back, and ends the frame |
| `MAX_SPANS` | Eight; the parts after these are left out |

## Platforms

| System | |
| --- | --- |
| Windows | Yes |
| Linux with X11 | With a window manager that announces `_NET_WM_MOVERESIZE`. Needs `libxcb` |
| Linux with Wayland, macOS | `take` gives `None`. A program that runs through XWayland has an X11 window |

## Limits

- The six pixels next to each edge resize the window, so a button can't be clicked there. Windows scales them with the DPI.
- Windows 11: the menu of layouts that shows over the maximize button doesn't appear. Snapping by dragging or with the keyboard does work.
- Linux: whether the window has a shadow is up to the window manager. Its menu with the right button needs one that knows `_GTK_SHOW_WINDOW_MENU`.

## Development

```sh
blood test
```

On Windows the tests make hidden windows and ask them what each place is. On Linux, CI moves, resizes and maximizes a real window with the mouse, on a virtual screen with Openbox.

## Related

- [blood-frost](https://github.com/msalexms/blood-frost): acrylic or mica behind a translucent window.
- [blood-clicks](https://github.com/msalexms/blood-clicks): right, middle and side clicks on the same kind of window.
- [blood-filedrop](https://github.com/msalexms/blood-filedrop): files dropped on a window from the Windows Explorer.

## Licence

MIT, see [LICENSE](LICENSE).
