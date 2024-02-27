- [Tags](#tags)

IMPORTANT: Using this module requires patching dwl with the [IPC](https://codeberg.org/dwl/dwl-patches/wiki/ipc) patch.

***

## Tags

The `tags` module displays the current tag state of [dwl](https://codeberg.org/dwl/dwl).

### Config

Addressed by `dwl/tags`

| option           | typeof   | default | description |
| ---------------- | -------  | ------- | ----------- |
| `num-tags`       | integer  | `9`     | The number of tags that configured in dwl. (Must match!).
| `tag-labels`     | array    |         | The label to display for each tag.
| `disable-click`  | bool     | `false` | If set to false, you can left click to set focused tag. Right click to toggle tag focus. If set to true this behavior is disabled.

### Style

- `#tags button`
- `#tags button.occupied`
- `#tags button.focused`
- `#tags button.urgent`

Note that occupied/focused/urgent status may overlap. That is, a tag may be both occupied and focused at the same time.