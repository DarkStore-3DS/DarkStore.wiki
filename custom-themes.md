You can make custom themes by adding them to the `Themes.json` file at `sdmc:/3ds/Universal-Updater/Themes.json`. To make your own simply add a new object to the JSON file, the name of the object will be the name of the theme, and set all of the items to the HTML style hex color you want.

Here is an example:
```json
{
    "Default": {
        "BGColor": "#262C4D",
        "BarColor": "#324962",
        "BarOutline": "#191E35",
        "BoxInside": "#1C213A",
        "BoxSelected": "#6C829B",
        "BoxUnselected": "#000000",
        "DownListPrev": "#1C213A",
        "EntryBar": "#324962",
        "EntryOutline": "#191E35",
        "MarkSelected": "#4D6580",
        "MarkUnselected": "#1C213A",
        "ProgressbarIn": "#4D6580",
        "ProgressbarOut": "#1C213A",
        "SearchBar": "#334B66",
        "SearchBarOutline": "#191E35",
        "SideBarIconColor": "#ADCCEF",
        "SideBarSelected": "#6C829B",
        "SideBarUnselected": "#4D6580",
        "TextColor": "#FFFFFF"
    }
}
```

## Themes
Here are some pre-made custom themes. Insert them within the outermost curly bracket layer of the file if you want to add them. (Don't forget to add a comma after the previous one)

### uwu color -r
A theme made by Universal-Bot's random color generator.

```json
"uwu color -r": {
    "BGColor": "#D8B50E",
    "BarColor": "#A53EE1",
    "BarOutline": "#F28CC5",
    "BoxInside": "#127896",
    "BoxSelected": "#FE9D3E",
    "BoxUnselected": "#DEE675",
    "DownListPrev": "#9FF147",
    "EntryBar": "#BE3CEC",
    "EntryOutline": "#B03442",
    "MarkSelected": "#D2176C",
    "MarkUnselected": "#F857AE",
    "ProgressbarIn": "#92C709",
    "ProgressbarOut": "#A14FCE",
    "SearchBar": "#C275AB",
    "SearchBarOutline": "#EFF875",
    "SideBarIconColor": "#8EB46F",
    "SideBarSelected": "#0F1E20",
    "SideBarUnselected": "#2B7042",
    "TextColor": "#CE50CF"
}
```