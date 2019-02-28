Post your example configurations!

Screenshots on wayland can be taken with [grim](https://github.com/emersion/grim) in combination with [slurp](https://github.com/emersion/slurp) to select a screen area.

## cjbassi's configuration:

<a href="https://i.imgur.com/Qbj43Uz.png"><img src="https://i.imgur.com/Qbj43Uz.png" title="source: imgur.com" /></a>

<details>
  <summary>config</summary>

```json
{
  "layer": "top",
  "position": "bottom",

  "modules-left": [
    "sway/workspaces",
    "custom/right-arrow-dark"
  ],
  "modules-center": [
    "custom/left-arrow-dark",
    "clock#1",
    "custom/left-arrow-light",
    "custom/left-arrow-dark",
    "clock#2",
    "custom/right-arrow-dark",
    "custom/right-arrow-light",
    "clock#3",
    "custom/right-arrow-dark"
  ],
  "modules-right": [
    "custom/left-arrow-dark",
    "pulseaudio",
    "custom/left-arrow-light",
    "custom/left-arrow-dark",
    "memory",
    "custom/left-arrow-light",
    "custom/left-arrow-dark",
    "cpu",
    "custom/left-arrow-light",
    "custom/left-arrow-dark",
    "temperature",
    "battery",
    "custom/left-arrow-light",
    "custom/left-arrow-dark",
    "tray"
  ],

  "custom/left-arrow-dark": {
    "format": ""
  },
  "custom/left-arrow-light": {
    "format": ""
  },
  "custom/right-arrow-dark": {
    "format": ""
  },
  "custom/right-arrow-light": {
    "format": ""
  },

  "sway/workspaces": {
    "disable-scroll": true,
    "format": "{name}"
  },

  "clock#1": {
    "format": "{:%a}"
  },
  "clock#2": {
    "format": "{:%H:%M}"
  },
  "clock#3": {
    "format": "{:%m-%d}"
  },

  "pulseaudio": {
    "format": "{icon}  {volume}%",
    "format-bluetooth": "{icon}  {volume}%",
    "format-muted": "",
    "format-icons": {
      "headphones": "",
      "default": [
        "",
        ""
      ]
    },
    "scroll-step": 5,
    "on-click": "pavucontrol"
  },
  "memory": {
    "interval": 5,
    "format": "Mem {}%"
  },
  "cpu": {
    "interval": 5,
    "format": "CPU {usage:2}%"
  },
  "battery": {
    "states": {
      "good": 95,
      "warning": 30,
      "critical": 15
    },
    "format": "{icon} {capacity}%",
    "format-icons": [
      "",
      "",
      "",
      "",
      ""
    ]
  },
  "tray": {
    "icon-size": 20
  }
}
```
</details>

<details>
  <summary>style.css</summary>

```css
* {
    font-size: 20px;
    font-family: monospace;
}

window#waybar {
    background: #292b2e;
    color: #fdf6e3;
}

#custom-right-arrow-dark, #custom-left-arrow-dark {
    color: #1a1a1a;
}
#custom-right-arrow-light, #custom-left-arrow-light {
    color: #292b2e;
    background: #1a1a1a;
}

#workspaces, #clock.1, #clock.2, #clock.3, #pulseaudio, #backlight, #memory, #cpu, #temperature, #battery, #tray {
    background: #1a1a1a;
}

#workspaces button {
    padding: 0 2px;
    color: #fdf6e3;
}
#workspaces button.focused {
    color: #268bd2;
}
#workspaces button:hover {
    box-shadow: inherit;
    text-shadow: inherit;
}
#workspaces button:hover {
    background: #1a1a1a;
    border: #1a1a1a;
    padding: 0 3px;
}

#pulseaudio {
    color: #268bd2;
}
#backlight {
    color: #b58900
}
#memory {
    color: #2aa198;
}
#temperature {
    color: #b58900
}
#cpu {
    color: #6c71c4;
}
#battery {
    color: #859900;
}

#clock, #pulseaudio, #backlight, #memory, #cpu, #temp, #battery {
    padding: 0 10px;
}
```
</details>

## Robinhuett's configuration:

<a href="https://i.imgur.com/XiE76Cn.png"><img src="https://i.imgur.com/XiE76Cn.png" title="source: imgur.com" /></a>

[Config, Style and Modules](https://github.com/Robinhuett/dotfiles/tree/master/.config/waybar)