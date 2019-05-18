- [Mode](#mode)
- [Window](#window)
- [Workspaces](#workspaces)

***

## Mode

The `mode` module displays the current binding mode of [sway](https://swaywm.org/).

### Config

Addressed by `sway/mode`

| option           | typeof  | default | description |
| ---------------- | ------- | ------- | ----------- |
| `format`         | string  | `{}`    | The format, how information should be displayed. On `{}` data gets inserted. |
| `rotate`		   | integer | 				| Positive value to rotate the text label. |
| `max-length`     | integer |         | The maximum length in character the module should display. |
| `on-click`       | string  |         | Command to execute when clicked on the module. |
| `on-click-right` | string  |               | Command to execute when you right clicked on the module. |
| `on-scroll-up`   | string  |         | Command to execute when scrolling up on the module. |
| `on-scroll-down` | string  |         | Command to execute when scrolling down on the module. |
| `tooltip` | bool  | `true`              | Option to disable tooltip on hover. |

#### Example:
```json
"sway/window": {
    "format": " {}",
    "max-length": 50
}
```

### Style

- `#mode`

## Window

The `window` module displays the title of the currently focused window in [sway](https://swaywm.org/).

### Config

Addressed by `sway/window`

| option           | typeof  | default | description |
| ---------------- | ------- | ------- | ----------- |
| `format`         | string  | `{}`    | The format, how information should be displayed. On `{}` data gets inserted. |
| `rotate`		   | integer | 				| Positive value to rotate the text label. |
| `max-length`     | integer |         | The maximum length in character the module should display. |
| `on-click`       | string  |         | Command to execute when clicked on the module. |
| `on-click-right` | string  |               | Command to execute when you right clicked on the module. |
| `on-scroll-up`   | string  |         | Command to execute when scrolling up on the module. |
| `on-scroll-down` | string  |         | Command to execute when scrolling down on the module. |
| `tooltip` | bool  | `true`              | Option to disable tooltip on hover. |

#### Example:
```json
"sway/window": {
    "format": "{}",
    "max-length": 50
}
```

### Style

- `#window`
- `window#waybar.empty` When no windows is in the workspace
- `window#waybar.solo` When one window is in the workspace
- `window#waybar.<app_id>` Where `app_id` is the app_id or `instance` name like (`chromium`) of the only window in the workspace 

## Workspaces

The `workspaces` module displays the currently used workspaces in [sway](https://swaywm.org/).

### Config

Addressed by `sway/workspaces`

| option           | typeof  | default  | description |
| ---------------- | ------- | -------- | ----------- |
| `all-outputs`    | bool    | `false`  | If set to `false`, workspaces will only be shown on the output they are on.<br>If set to `true` all workspaces will be shown on every output. |
| `format`         | string  | `{name}` | The format, how information should be displayed. |
| `format-icons`   | array   |          | Based on the workspace name and state, the corresponding icon gets selected.<br>See [`Icons`](#module-workspaces-config-icons) |
| `disable-scroll` | bool    | `false`  | If set to `false`, you can scroll to cycle through workspaces.<br>If set to `true` this behaviour is disabled. |
| `disable-scroll-wraparound` | bool | `false` | If set to `false`, scrolling on the workspace indicator will wrap around to the first workspace when reading the end, and vice versa.<br>If set to `true` this behavior is disabled. |
| `disable-bar-scroll` | bool | `false` | If set to `false`, you can scroll to cycle throughout workspaces from the entire bar.<br>If set to `true` this behaviour is disabled. |
| `disable-markup` | bool    | `false`  | If set to `true`, button label will escape pango markup. |

#### Format replacements:

| string    | replacement |
| --------- | ----------- |
| `{name}`  | Name of the workspace, as defined by sway |
| `{icon}`  | Icon, as defined in `format-icons`. |
| `{index}` | Index of the workspace |

<a name="module-workspaces-config-icons"></a>

#### Icons:

Additional to workspace name matching, the following `format-icons` can be set.

| port name    | note |
| ------------ | ---- |
| `default`    | Will be shown, when no string matches is found. |
| `urgent`     | Will be shown, when workspace is flaged as urgent|
| `focused`    | Will be shown, when workspace is focused |

#### Example:

```
"sway/workspaces": {
    "disable-scroll": true,
    "all-outputs": true,
    "format": "{name}: {icon}",
    "format-icons": {
        "1": "",
        "2": "",
        "3": "",
        "4": "",
        "5": "",
        "urgent": "",
        "focused": "",
        "default": ""
    }
}
```

### Style

- `#workspaces button`
- `#workspaces button.visible`
- `#workspaces button.focused`
- `#workspaces button.urgent`
