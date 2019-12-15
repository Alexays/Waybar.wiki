The `clock` module displays the current date and time.

### Config

Addressed by `clock`

| option           | typeof  | default    | description |
| ---------------- | ------- | ---------- | ----------- |
| `interval`       | integer | 60         | The interval in which the information gets polled. |
| `format`         | string  | `{:%H:%M}` | The format, how the date and time should be displayed. |
| `max-length`     | integer |            | The maximum length in character the module should display. |
| `rotate`		   | integer | 				| Positive value to rotate the text label. |
| `on-click`       | string  |            | Command to execute when clicked on the module. |
| `on-click-middle` | string  |              | Command to execute when you middle clicked on the module using mousewheel. |
| `on-click-right` | string  |               | Command to execute when you right clicked on the module. |
| `on-scroll-up`   | string  |            | Command to execute when scrolling up on the module. |
| `on-scroll-down` | string  |            | Command to execute when scrolling down on the module. |
| `smooth-scrolling-threshold` | double  |              | Threshold to be used when scrolling. |

For valid format options have a look [here](http://www.cplusplus.com/reference/ctime/strftime/).

#### Example:
```
"clock": {
    "interval": 60,
    "format": "{:%H:%M}",
    "max-length": 25
}
```

### Style

- `#clock`
