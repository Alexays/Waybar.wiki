- [Tags](#tags)

IMPORTANT: Using this module requires patching dwl with the [IPC](https://github.com/djpohly/dwl/wiki/ipc) patch.

***

## Tags

The `tags` module displays the current tag state of [dwl](https://github.com/djpohly/dwl).

### Config

Addressed by `dwl/tags`

### Style

- `#tags button`
- `#tags button.occupied`
- `#tags button.focused`
- `#tags button.urgent`

Note that occupied/focused/urgent status may overlap. That is, a tag may be both occupied and focused at the same time.