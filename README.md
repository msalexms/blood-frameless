<p align="center"><img src=".github/header.svg" alt="blood-frameless: Windows without the title bar of the system" width="100%"></p>

# blood-frameless

[![CI](https://github.com/msalexms/blood-frameless/actions/workflows/test.yml/badge.svg?branch=main)](https://github.com/msalexms/blood-frameless/actions/workflows/test.yml) [![Release](https://img.shields.io/github/v/release/msalexms/blood-frameless?color=d3202f)](https://github.com/msalexms/blood-frameless/releases) ![Blood 0.0.19](https://img.shields.io/badge/Blood-0.0.19-d3202f) ![Platforms](https://img.shields.io/badge/platform-Windows-grey) [![Licence: MIT](https://img.shields.io/badge/licence-MIT-grey)](LICENSE)

**Windows without the title bar of the system, for [Blood](https://github.com/anomalyco/blood) programs that draw their own.**

The window keeps all the rest: its shadow, its edges to resize it, snapping, and the animations of minimizing and maximizing. For a window made by a toolkit that doesn't offer it, such as Blood's own `ui`: all it needs is the window's `HWND`.

## Features

- The inside becomes the whole window; the shadow and animations of the system stay.
- Parts of the top that move the window, maximize it with a double click and open its menu with the right button, all done by Windows.
- Edges that still resize it.
- Minimize and maximize for your own buttons.
- The title bar of the system can be given back.
- No global state: what it needs is kept as properties of the window.

## Install

Requires Blood 0.0.19. Blood is pre-alpha, so expect this library to change with it.

In your `package.blood`:

```blood
deps: [
    Dep {
        name: "frameless",
        source: .Git { url: "https://github.com/msalexms/blood-frameless", tag: "v0.1.0" },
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

/// Call it when the window opens, and again when it changes size.
fn dress(window: u64, width: i32) needs { frameless.FrameSys } {
    if frameless.take(window) {
        // The top moves the window, but for the buttons at its right, which the program draws.
        frameless.caption(window, BAR, [(0, width - BUTTONS)])
    }
}
```

## Guide

The functions run on the thread that made the window. Sizes are pixels: multiply by the scale of the window if your toolkit measures in points.

Your program gets no clicks in the parts given to `caption`, and gets them everywhere else.

### How it works

`take` adds a procedure of its own to the window with `SetWindowSubclass`, which leaves the toolkit's in place. It answers `WM_NCCALCSIZE`, so that the inside is the whole window; `WM_NCHITTEST`, for the edges and the parts of `caption`; and `WM_NCACTIVATE`, so that the old bar isn't painted. What it needs to know is kept as properties of the window: nothing is global. A window that covers the screen, without `WS_CAPTION`, is left alone.

## API

| API | What it does |
| --- | --- |
| `take(window)` | Takes the title bar away. False when the system refuses. Calling it again changes nothing |
| `caption(window, height, spans)` | Which parts of the first `height` pixels act as a title bar, each from a pixel to another |
| `minimize(window)`, `toggle_maximized(window)`, `is_maximized(window)` | For the buttons of the program |
| `give_back(window)` | Puts the title bar of the system back |
| `MAX_SPANS` | Eight; the parts after these are left out |

## Platforms

Windows only. Elsewhere `take` returns false: leave the bar of the system there, and don't draw yours.

## Limits

- The six pixels (at 96 DPI, scaled with the DPI) next to each edge resize the window, so a button can't be clicked there.
- The menu of layouts that Windows 11 shows over the maximize button doesn't appear. Snapping by dragging or with the keyboard does work.

## Development

```sh
blood test
```

On Windows the tests make hidden windows and ask them what each place is. CI runs on Linux, where only the tests that need no window do anything.

## Related

- [blood-frost](https://github.com/msalexms/blood-frost): acrylic or mica behind a translucent window.
- [blood-clicks](https://github.com/msalexms/blood-clicks): right, middle and side clicks on the same kind of window.
- [blood-filedrop](https://github.com/msalexms/blood-filedrop): files dropped on a window from the Windows Explorer.

## Licence

MIT, see [LICENSE](LICENSE).
