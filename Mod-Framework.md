# Folder Structure
* folder name: lowercase and separated with dashes<br><br>
![Folder Name Example](https://cdn.discordapp.com/attachments/381921105058988034/490933599063900161/unknown.png)<br><br>
* folder content: mod.js, package.json, and (optionally) definitions.db<br><br>
![Folder Content Example](https://cdn.discordapp.com/attachments/381921105058988034/490934522687389708/unknown.png)<br><br>

# package.json
**This file must exist or your mod will not load**
```js
{
    // Recommend
    "name": "notSoCoolModName",
    "ccmodHumanName": "Cool Mod Name",
    "description": "Does cool stuff",
    "main": "mod.js",
    
    // Optional
    "table": "definitions.db",
    "version": "1.0.0",

    "ccmodDependencies": {
        // example key values

        // built-in 
        "ccloader": "^1.0.0",
        "crosscode": "^1.1.0"
     },

     // Not recommended for beginners
     "assets": []
}
```
### Keys
* name - A string representing the internal name of your mod. If none is specified, then the folder name is used instead. 
* ccmodHumanName - A string representing the displayed name of your mod. If none is specified, then the name field is used.
* description - A brief description about the mod.
* main - a path to the JavaScript file to be executed when your mod is ran.
   NOTE: There is no expressed limit, but it is recommend to keep names shorter than 20 characters. 
* table - the list of definitions the mod depends on. 


   NOTE: There is no expressed limit of characters, but the shorter the better.
   NOTE: If any of the dependency checks fail then the mod will not load.
* ccmodDependencies - A list of dependencies including other mods `ccloader` and `crosscode` or vanilla DLC `post-game`, `manlea`, `ninja-skin`, `fish-gear`, `flying-hedgehag`, `scorpion-robo`, `snowman-tank`

* version - <See [semver.org](https://semver.org/) for more information



