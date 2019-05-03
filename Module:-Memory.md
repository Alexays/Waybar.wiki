The `memory` module displays the current memory utilization.

### Config

Addressed by `memory`

| option           | typeof  | default | description |
| ---------------- | ------- | ------- | ----------- |
| `interval`       | integer | 30      | The interval in which the information gets polled. |
| `format`         | string  | `{}%`   | The format, how information should be displayed. On `{}` data gets inserted. |
| `rotate`		   | integer | 				| Positive value to rotate the text label. |
| `states`         | array   |               | A number of memory utilization states which get activated on certain percentage thresholds.<br>See [States](https://github.com/Alexays/Waybar/wiki/States) |
| `max-length`     | integer |         | The maximum length in character the module should display. |
| `on-click`       | string  |         | Command to execute when clicked on the module. |
| `on-click-right` | string  |               | Command to execute when you right clicked on the module. |
| `on-scroll-up`   | string  |         | Command to execute when scrolling up on the module. |
| `on-scroll-down` | string  |         | Command to execute when scrolling down on the module. |
| `tooltip` | bool  | `true`              | Option to disable tooltip on hover. |

#### Example:
```
"memory": {
    "interval": 30,
    "format": "{}% ",
    "max-length": 10
}
```

### Style

- `#memory`
