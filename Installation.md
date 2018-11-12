Which Distro are you using?

- [Arch Linux](#arch-linux)
- [Void Linux](#void-linux)
- [Other](#other)

## Arch Linux

On Arch Linux you can simply install Waybar from the AUR.

The Package is called [waybar-git](https://aur.archlinux.org/packages/waybar-git/).

## Void Linux

On Void linux the package is available as `waybar`

## Other

To build and install Waybar just run:

```sh
git clone https://github.com/Alexays/Waybar && cd Waybar
meson build
ninja -C build
sudo ninja -C build install
```