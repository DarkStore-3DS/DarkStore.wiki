The `move` function has 3 parameters. It moves the `oldFile` to `newFile`.

- `oldFile` -> The file to copy
- `newFile` -> Where to copy to
- `message` -> The message to show while copying

Example:
```json
{
    "type": "move",
    "oldFile": "sdmc:/example.3dsx",
    "newFile": "sdmc:/3ds/example.3dsx",
    "message": "Moving example.3dsx to sdmc:/3ds"
}
```