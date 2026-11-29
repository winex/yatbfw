# yatbfw

Yes another task bar for Wayland.

This is a simple taskbar that can be used in wayland compositors that implements foreign-toplevel and layer-shell protocols. It can be configured with a simple settings file written in JSON.

## Features

* Taskbar (focus on click; toggle maximize on second click; close on middleclick)
* Launchers on the left and right side
* Tooltips
* Icon theme setting
* Clock
* Style colors and size
* Top or bottom position

## Building

Dependencies are:

* [cmake](https://github.com/Kitware/CMake)
* C++17 compiler
* [wayland-scanner++](https://github.com/NilsBrause/waylandpp)
* [libcairo](https://cairographics.org/)
* [libRSVG](https://wiki.gnome.org/Projects/LibRsvg)
* [jsoncpp](https://github.com/open-source-parsers/jsoncpp)

### Archlinux

`sudo pacman -S pkgconf waylandpp cairo librsvg wayland-protocols jsoncpp`

### Debian and debian-based

`sudo apt install pkgconf wayland-scanner++ libjsoncpp-dev wayland-protocols waylandpp-dev librsvg2-dev`

Then run these comands:
```
cmake -DCMAKE_INSTALL_PREFIX=$HOME -S ./ -B build/
make -C build/ install
```

Then edit "~/.config/yatbfw.json" to configure your taskbar.

### Build steps explanation

Configure CMake build system in project root:

```
cmake -DCMAKE_INSTALL_PREFIX=$HOME -DCMAKE_BUILD_TYPE=Release -S ./ -B build/
```

- default prefix is `/usr/local`, but you may choose `$HOME` to
install for current user (*correct way to test projects*) or even `/usr` for
final system-wide installation (**by package maintainers**)
- remove `-DCMAKE_BUILD_TYPE=Release` for debug builds

Compile:

```
make -C build/
```
**NOTE:** if this step succeeds, you can already run: `./build/yatbfw`)

Install (optional):

```
make -C build/ install
```
**NOTE:** use `make install DESTDIR=tmp/` if you want to inspect tree

## Settings

In the example folder you can find examples of how to configure it.
