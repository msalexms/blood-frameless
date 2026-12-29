# Changelog

## 0.2.3

For Blood 0.0.26.

- Fixed: Blood refused the library as a `.Git` dependency, the way the README says to install it, because the procedure of the window provided the system calls by itself. Now it asks for them. Before, it only worked as a package of the same workspace.
- The README says what Blood's own `ui` offers since 0.0.26.

## 0.2.2

For Blood 0.0.26. It does the same as 0.2.1, which is the one for Blood 0.0.23.

## 0.2.1

For Blood 0.0.23. The one for Blood 0.0.19 is 0.2.0.

- Fixed: on Linux, `give_back` sometimes left the window without its title bar.

## 0.2.0

- Linux with X11. The window manager moves and resizes the window.
- **Changed**: `Frame.take` gives a `Frame`, and the rest are its methods. Call `turn` often: on Windows it does nothing.

## 0.1.0

The first version: a window without its title bar, with edges that resize it and parts of the top that move it.
