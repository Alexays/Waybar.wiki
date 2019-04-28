The `backlight` module displays the current backlight level.

### Config

Addressed by `backlight`

| option           | typeof  | default      | description |
| ---------------- | ------- | -------------| ----------- |
| `interval`       | integer | 2            | The interval in which the information gets polled. |
| `format`         | string  | `{percent}%` | The format, how information should be displayed. On `{}` data gets inserted. |
| `max-length`     | integer |              | The maximum length in characters the module should display. |
| `rotate`		   | integer | 				| Positive value to rotate the text label. |
| `on-click`       | string  |              | Command to execute when clicked on the module. |
| `on-click-right` | string  |              | Command to execute when you right click on the module. |
| `on-scroll-up`   | string  |              | Command to execute when scrolling up on the module. |
| `on-scroll-down` | string  |              | Command to execute when scrolling down on the module. |

#### Example:
```
"backlight": {
    "device": "intel_backlight",
    "format": "{percent}% {icon}",
    "format-icons": ["", ""]
}
```

### Style

- `#backlight`
