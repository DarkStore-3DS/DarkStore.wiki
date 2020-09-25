The Function `extractFile` contains 4 Parameters.

`file` -> The Path to the Archive.

`input` -> What exactly in the Archive should be extracted? This will be parsed as a RegExp

`output` -> Where should it be extracted?

`message` -> Message while extracting.

You can find an example for a folder here:
```json
		{
			"type": "extractFile",
			"file": "/Spritesheets.zip",
			"input": "",
			"output": "/LeafEdit/",
			"message": "Extracting SpriteSheets... please wait."
		}
```
<sup>*Note that the output folders **must** end in a `/`*</sup>

and an example for a file here:
```json
		{
			"type": "extractFile",
			"file": "/LeafEdit.7z",
			"input": "LeafEdit.3dsx",
			"output": "/3ds/LeafEdit.3dsx",
			"message": "Extracting SpriteSheets... please wait."
		}
```