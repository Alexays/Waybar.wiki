The configuration uses the JSON file format and named `config`.

Icons used in exemple config is `FontAwesome`

Also keep an eye on this [exemple config](https://github.com/Alexays/Waybar/blob/master/resources/config)
```javascript
{
    // "layer": "top", // Waybar at top layer
    // "position": "bottom", // Waybar at the bottom of your screen
    // "height": 30, // Waybar height
    // "width": 1280, // Waybar width
    // Choose the order of the modules
    "modules-left": ["sway/workspaces", "custom/spotify"],
    "modules-center": ["sway/window"],
    "modules-right": ["pulseaudio", "network", "cpu", "memory", "battery", "clock"],
    // Modules configuration
    "workspaces": {
        "format-icons": {
            "1": "",
            "2": "",
            "3": "",
            "4": "",
            "5": ""
        }
    },
    "cpu": {
        "format": "{}% "
    },
    "memory": {
        "format": "{}% "
    },
    "battery": {
        "format": "{capacity}% {icon}",
        "format-icons": ["", "", "", "", ""]
    },
    "network": {
        "interface": "wlp2s0",
        "format": "{essid} ({signalStrength}%) "
    },
    "pulseaudio": {
        "format": "{volume}% {icon}",
        "format-muted": "",
        "format-icons": ["", ""]
    },
    "custom/spotify": {
        "format": " {}",
        "exec": "$HOME/.bin/mediaplayer.sh"
    }
}
```