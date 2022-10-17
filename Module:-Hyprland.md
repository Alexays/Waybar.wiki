- [Window](#window)
- [Language](#language)

***

## Window

The `window` module displays the title of the currently focused window of [Hyprland](https://github.com/hyprwm/Hyprland), the Wayland compositor.

### Configuration

Addressed by `hyprland/window`

| option             | typeof  | default | description |
| ------------------ | ------- | ------- | ----------- |
| `format`           | string  | `{}`    | The format, how information should be displayed. On `{}` the current window title is displayed.|
| `separate-outputs` | bool    | false   | Show the active window of the monitor the bar belongs to, instead of the focused window. |

#### Example:

```json
"hyprland/window": {
    "format": "👉 {}",
    "separate-outputs": true
}
```

### Style

- *#window*

#### Example:

```css
#window {
    border-radius: 20px;
    padding-left: 10px;
    padding-right: 10px;
}
```

*** 

## Language

The `language` module displays the currently selected keyboard language (layout) for [Hyprland](https://github.com/hyprwm/Hyprland), the Wayland compositor.

### Configuration

Addressed by `hyprland/language`

| option           | typeof  | default | description |
| ---------------- | ------- | ------- | ----------- |
| `format`         | string  | `{}`    | The format, how information should be displayed. On `{}` the current layout's full name is displayed.|
| `keyboard-name`  | string  |         | Which keyboard to use, from the output of `hyprctl devices`. You should use the option that begins with "AT Translated set..."
| `format-<lang>`  | string  |         | Provide an alternative name to display per language where <lang> is the language of your choosing. Can be passed multiple times with multiple languages as shown by the example below.| 

#### Example:

```json
"hyprland/language": {
    "format": "Lang: {}",
    "format-us": "AMERICA, HELL YEAH!",
    "format-tr": "As bayrakları",
    "keyboard-name": "AT Translated Set 2 keyboard"
}
```

### Style

- *#language*

#### Example:

```css
#language {
    border-radius: 20px;
    padding-left: 10px;
    padding-right: 10px;
}
```


