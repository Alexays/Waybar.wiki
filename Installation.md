Which Distro are you using?

- [Arch Linux](#arch-linux)
- [Fedora](#fedora)
- [Gentoo Linux](#gentoo-linux)
- [openSUSE](#opensuse)
- [Void Linux](#void-linux)
- [Other](#other)

## Arch Linux

On Arch Linux, you can simply install [waybar](https://www.archlinux.org/packages/community/x86_64/waybar/) from community. You can also install [waybar-git](https://aur.archlinux.org/packages/waybar-git/) from the AUR.

## Fedora

On Fedora, waybar is also in the official repositories. Install with `dnf install waybar`.

## Gentoo Linux

On Gentoo Linux, the package is available as `gui-wm/sway`. Install with `emerge -a gui-wm/sway`.

## openSUSE

On openSUSE, waybar is in the official repositories. Install with `zypper in waybar`. See [devel project](https://build.opensuse.org/package/show/X11:Wayland/waybar).

## Void Linux

On Void Linux, the package is available as `Waybar`. Install with `xbps-install -S Waybar`.

## Other

To build and install Waybar just run:

```sh
git clone https://github.com/Alexays/Waybar && cd Waybar && sudo make install
```

-----

## How to use with Sway?

First, ensure you have the `otf-font-awesome` package installed. These are free fonts provided by Fonts Awesome and commonly used in Waybar configurations. You can can download the OTF fonts package from [this link](https://fontawesome.com/how-to-use/on-the-desktop/setup/getting-started).                                                                                           

You can use Waybar by defining in your Sway config file:
```
bar {
    swaybar_command waybar
}
```

or at the end of your sway config file

```
exec waybar
```