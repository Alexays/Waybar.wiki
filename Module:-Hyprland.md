- [Window](#window)

***

## Window

The window module displays the title of the currently focused window of [Hyprland](https://github.com/hyprwm/Hyprland), the Wayland compositor.

### Configuration

Addressed by `hyprland/window`


| option           | typeof  | default | description |
| ---------------- | ------- | ------- | ----------- |
| `format`         | string  | `{}`    | The format, how information should be displayed. On `{}` the current window title is displayed.|


#### Example:

```json
"hyprland/window": {
    "format": "👉 {}"
}
```

### Style

- *#window*

#### Example:

```
#window {
    border-radius: 20px;
    padding-left: 10px;
    padding-right: 10px;
}
```


