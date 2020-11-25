# How to create a gui

Gui creation is rather straightforwards. All Gui's get stored in `/plugins/GuiManager/guis`, Gui's may be placed directly in the `/guis` directory, or server administrators may make subfolders in `/guis` (EG: `/guis/help_guis`) to put Gui files in. To make a new Gui you simple create a new JSON file in that directory and continue scrolling on this page to see what contents go in it :)

## Step One: Required fields

Each Gui has a few required JSON Fields, here is what a GuiConfig with only the minimum JSON fields look like:

```json
{
  "guiKey": "example",
  "displayName": "&c&l&oExample for you &e&o%player_name%",
  "slots": 9,
  "openCommands": [
    "example"
  ],
  "openPermission": "example.open",
  "items": []
}
```

***If you are following this step by step, leave the `items` fields alone!***

You may find all of these fields & additional fields [here](https://github.com/CloudLiteMC/GuiManager/wiki/Required-Gui-Fields-Explanation)

