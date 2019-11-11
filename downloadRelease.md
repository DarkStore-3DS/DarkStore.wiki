The Function `downloadRelease` contains 4 Parameters, but it can have 5, if you like to include `prereleases` as well.

`repo` -> The Repository from which to download.

`file` -> The Name of the File.

`output` -> Where should the File be placed?

*optional* `includePrereleases` -> `true / false`!

`message` -> The Message which should be displayed while downloading.

You can find an example here:
```
        {
            "type": "downloadRelease",
            "repo": "Universal-Team/Universal-Updater",
            "file": "Universal-Updater.cia",
            "output": "sdmc:/Universal-Updater.cia",
            "includePrereleases": false,
            "message": "Downloading Universal-Updater.cia"
        }