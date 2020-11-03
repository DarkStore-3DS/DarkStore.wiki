The `move` function has 3 parameters. It moves the `oldFile` to `newFile`.

- `old` -> The file to copy
- `new` -> Where to copy to
- `message` -> The message to show while moving

Example:
```json
{
    "type": "move",
    "old": "sdmc:/example.3dsx",
    "new": "sdmc:/3ds/example.3dsx",
    "message": "Moving example.3dsx to sdmc:/3ds"
}
```