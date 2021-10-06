- [How do I add multiple instances of a module?](#how-do-i-add-multiple-instances-of-a-module)
- [The Workspace-Buttons have a strange hover effect](#the-workspace-buttons-have-a-strange-hover-effect)
- [How can I generate a debug build?](#how-can-i-generate-a-debug-build)
- [The icons from the default configuration aren't rendered](#the-icons-from-the-default-configuration-arent-rendered)
- [How do I display text?](#how-do-i-display-text)
- [How can I prevent modules from changing size?](#how-can-i-prevent-modules-from-changing-size)
- [How to use with Sway?](#how-to-use-with-sway)
- [How can I temporarily hide the bars?](#how-can-I-temporarily-hide-the-bars)
- [How can I reload the configuration without restarting waybar?](#how-can-I-reload-the-configuration-without-restarting-waybar)

***

## How do I add multiple instances of a module?

Have a look here: [Multiple instances of a module](https://github.com/Alexays/Waybar/wiki/Configuration#multiple-instances-of-a-module)

## The Workspace-Buttons have a strange hover effect

It's not a bug, the original issue [#60](https://github.com/Alexays/Waybar/issues/60).

But if you don't like the effect you can disable it by adding the following snippet to your `style.css`:
```css
#workspaces button:hover {
    box-shadow: inherit;
    text-shadow: inherit;
}
```

Additionally, to remove all hover effects from workspaces, add the following in addition to the above:
```css
#workspaces button:hover {
    background: <original-color>;
    border: <original-color>;
    padding: 0 3px;
}
```

## How can I generate a debug build?

A debug build can be helpfull when fixing bugs, because it generates a backtrace with debugging symbols.

This can be done with:
```sh
make build-debug
```

## The icons from the default configuration aren't rendered

You need to install `otf-font-awesome`. See here on how to install the [Font Awesome OTF package](https://github.com/Alexays/Waybar/wiki/Installation#how-to-use-with-sway).

## How do I display text?

Create a [Custom](./Module:-Custom) module with the `format` field specified with your text.

## How can I prevent modules from changing size?

First make sure to set a monospace font:
```css
* {
    font-family: monospace;
}
```
Then change the module format so that it stays at a fixed width. Waybar uses [fmt](https://github.com/fmtlib/fmt) for formatting so the following syntax is an example of how to set the CPU percentage to be at least 2 characters wide:
```jsonc
"format": "{usage:2}%"
```

## How to use with Sway?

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

## How can I temporarily hide the bars?
You can toggle the visibility of the bars with:
```sh
killall -SIGUSR1 waybar
```

## How can I reload the configuration without restarting waybar?
***Only works on waybar after version v0.9.5***
```sh
killall -SIGUSR2 waybar
```