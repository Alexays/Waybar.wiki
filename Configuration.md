The configuration uses the JSON file format and named `config`.

Also keep an eye on this [exemple config](https://github.com/Alexays/Waybar/blob/master/resources/config)
```json
{
    "modules-left": ["workspaces"],
    "modules-right": ["pulseaudio", "network", "cpu", "memory", "battery", "clock"],
    "cpu": {
        "format": "{}% "
    },
    "memory": {
        "format": "{}% "
    },
    "battery": {
        "format": "{}% "
    },
    "network": {
        "interface": "wlp2s0",
        "format": "{essid} ({signalStrength}%) "
    },
    "pulseaudio": {
        "format": "{}% ",
        "format-muted": ""
    }
}
```