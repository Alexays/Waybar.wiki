The `backlight` module displays the current backlight level.

### Config

Addressed by `backlight`

| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
| `interval`       | integer | 2            | The interval in which the information gets polled. |
| `format`         | string  | `{percent}%` | The format, how information should be displayed. On `{}` data gets inserted. |
| `max-length`     | integer |              | The maximum length in characters the module should display. |
| `rotate`		   | integer | 				| Positive value to rotate the text label. |
| `states`         | array   |               | A number of backlight states which get activated on certain brightness levels.<br>See [States](https://github.com/Alexays/Waybar/wiki/States) |
| `on-click`       | string  |              | Command to execute when clicked on the module. |
| `on-click-middle` | string  |              | Command to execute when you middle clicked on the module using mousewheel. |
| `on-click-right` | string  |              | Command to execute when you right click on the module. |
| `on-scroll-up`   | string  |              | Command to execute when scrolling up on the module. |
| `on-scroll-down` | string  |              | Command to execute when scrolling down on the module. |
| `smooth-scrolling-threshold` | double  |              | Threshold to be used when scrolling. |

#### Example:
```jsonc
"backlight": {
    "device": "intel_backlight",
    "format": "{percent}% {icon}",
    "format-icons": ["", ""]
}
```

### Style

- `#backlight`
