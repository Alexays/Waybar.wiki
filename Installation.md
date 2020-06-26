Which Distro are you using?

- [Arch Linux](#arch-linux)
- [Fedora](#fedora)
- [Gentoo Linux](#gentoo-linux)
- [openSUSE](#opensuse)
- [Ubuntu](#ubuntu)
- [Void Linux](#void-linux)
- [Other](#other)

## Arch Linux

On Arch Linux, you can simply install [waybar](https://www.archlinux.org/packages/community/x86_64/waybar/) from community. You can also install [waybar-git](https://aur.archlinux.org/packages/waybar-git/) from the AUR.

## Fedora

On Fedora, Waybar is also in the official repositories. Install with `dnf install waybar`.

## Gentoo Linux

On Gentoo Linux, the package is currently broken and in need of a maintainer. See https://bugs.gentoo.org/714834 and https://bugs.gentoo.org/712236 for detail.

## openSUSE

On openSUSE, Aybar is in the official repositories. Install with `zypper in waybar`. See [devel project](https://build.opensuse.org/package/show/X11:Wayland/waybar).

## Ubuntu

On Ubuntu, since version 20.04 LTS ("Focal Fossa"), Waybar is available as `waybar` in `universe`. Install with `apt-get install waybar`. See the [Ubuntu Packages page](https://packages.ubuntu.com/search?keywords=waybar&searchon=names&suite=all&section=all).

## Void Linux

On Void Linux, the package is available as `Waybar`. Install with `xbps-install -S Waybar`.

## Other

To build and install Waybar just run:

```sh
git clone https://github.com/Alexays/Waybar && cd Waybar && sudo make install
```

-----

## How to use with Sway?

First, ensure you have the `otf-font-awesome` package installed. These are free fonts provided by Fonts Awesome and commonly used in Waybar configurations. You can also download the OTF fonts package from [this link](https://fontawesome.com/how-to-use/on-the-desktop/setup/getting-started).                                                                                           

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