Each item in the UniStore must have one `info` section, here is an example and explanation:

```json
"info": {
    "title": "Universal-Updater",
    "author": "Universal-Team",
    "version": "v2.5.1",
    "category": ["utility"],
    "console": ["3DS"],
    "description": "A multiapp, JSON script-based updater for Nintendo 3DS",
    "license": "gpl-3.0",
    "icon_index": 0,
    "sheet_index": 0,
    "last_updated": "2020-07-02 at 14:03 (UTC)"
}
```

- `title` is the name of the app, shown in the list and searchable
- `author` is the creator of the app, shown in the list and searchable
- `version` is the version of the app, used to check if its been updated
- `category` is an array of the categories of the app, used for filtering
- `console` is an array of the consoles the app is for, usually `DS` and/or `3DS`
- `description` is the description to show when selected
- `license` is the license the app uses
- `icon_index` is the index of the icon inside the t3x sprite sheet, use `-1` if it doesn't have one
- `sheet_index` is the t3x sprite sheet that the icon is in, if left out `0` will be used
- `last_updated` is the date and time the app was last updated, used for sorting by last updated so YYYY-MM-DD HH:MM is recommended