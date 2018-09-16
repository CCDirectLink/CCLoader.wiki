# Folder Structure
* folder name: lowercase and separated with dashes<br><br>
![Folder Name Example](https://cdn.discordapp.com/attachments/381921105058988034/490933599063900161/unknown.png)<br><br>
* folder content: mod.js, package.json, and (optionally) definitions.db<br><br>
![Folder Content Example](https://cdn.discordapp.com/attachments/381921105058988034/490934522687389708/unknown.png)<br><br>

# package.json
* This file must exist or your mod will not load
```js
{
    // Recommend
    "name" : "Cool Mod Name",
    "description" : "Does cool stuff",

    // where the source of the mod
    "main" : "mod.js",
    
    // Optional
    "table" : "definitions.db",
    "version" : "1.0.0",// mod version
 
    // what the mod depends on
    // NOTE: The mod will not run if
    // any of the dependencies checks fail
    "dependencies" : {
        // example key values

        // built-in 
        "ccloader" : ">= 1.0.0",
        "crosscode" : ">= 0.9.5"
         
         // You can specify other mods by typing their name as the key 
         // and the version requirement as the string value 
     },
     
     // TODO: Research
     "assets" : []
}
```



