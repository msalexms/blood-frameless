# blood-frameless

**Windows without the title bar of the system, for [Blood](https://github.com/anomalyco/blood) programs that draw their own.** The window keeps all the rest: its shadow, its edges to resize it, snapping, and the animations of minimizing and maximizing. For a window made by a toolkit that doesn't offer it, such as Blood's own `ui`: all it needs is the window's `HWND`.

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

## Install

Requires Blood 0.0.19. Add to your `package.blood`:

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

## Use

| Function | Does |
| --- | --- |
| `take(window)` | Takes the title bar away. False when the system can't. Calling it again changes nothing |
| `caption(window, height, spans)` | Which parts of the first `height` pixels act as a title bar, each from a pixel to another. Eight at most |
| `minimize(window)`, `toggle_maximized(window)`, `is_maximized(window)` | For the buttons of the program |
| `give_back(window)` | Puts the title bar of the system back |

They run on the thread that made the window. Sizes are pixels: multiply by the scale of the window if your toolkit measures in points.

The parts given to `caption` move the window when dragged, maximize it with a double click and open its menu with the right button, all done by Windows. Your program gets no clicks there, and gets them everywhere else.

## How it works

`take` adds a procedure of its own to the window with `SetWindowSubclass`, which leaves the toolkit's in place. It answers `WM_NCCALCSIZE`, so that the inside is the whole window; `WM_NCHITTEST`, for the edges and the parts of `caption`; and `WM_NCACTIVATE`, so that the old bar isn't painted. What it needs to know is kept as properties of the window: nothing is global. A window that covers the screen, without `WS_CAPTION`, is left alone.

## Limits

- Only Windows. Elsewhere `take` returns false: leave the bar of the system there, and don't draw yours.
- The six pixels next to each edge resize the window, so a button there can't be clicked by them.
- The menu of layouts that Windows 11 shows over the maximize button doesn't appear. Snapping by dragging or with the keyboard does work.

## Develop

`blood test` makes hidden windows and asks them what each place is.
