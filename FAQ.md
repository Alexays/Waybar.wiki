- [How do I add multiple instances of a module?](#how-do-i-add-multiple-instances-of-a-module)
- [The Workspace-Buttons have a strange hover effect](#the-workspace-buttons-have-a-strange-hover-effect)
- [How can I generate a debug build?](#how-can-i-generate-a-debug-build)
- [The icons from the default configuration aren't rending](#the-icons-from-the-default-configuration-arent-rending)
- [How do I display text?](#how-do-i-display-text)

***

## How do I add multiple instances of a module?

Have a look here: [Multiple instances of a module](https://github.com/Alexays/Waybar/wiki/Configuration#multiple-instances-of-a-module)

## The Workspace-Buttons have a strange hover effect

This is a bug, wich is tracked in [#60](https://github.com/Alexays/Waybar/issues/60).

This can also be fix by adding the following snippet to your `style.css`:
```css
#workspaces button:hover {
  box-shadow: inherit;
  text-shadow: inherit;
}
```

## How can I generate a debug build?

A debug build can be helpfull when fixing bugs, because it generates a backtrace with debugging symbols.

This can be done with:
```sh
make build-debug
```

## The icons from the default configuration aren't rending

You need to install `otf-font-awesome`

## How do I display text?

Create a [Custom](./Module:-Custom) module with the `format` field specified with your text.