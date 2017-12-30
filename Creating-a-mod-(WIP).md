### Basics
For a mod to be recognized, it needs to be stored in a folder. 

# Folder Structure

### Folder Naming
This is conventionally the name of the mod lowercased and spaces replaced with dashes. 

### Folder Contents
The bare minimum is a configuration file and JavaScript file.


# Configuration file
The file must be named package.json and formatted as valid JSON data.

Example:
```js
{
     "main" : "mod.js",
     "name" : "First Mod",
     "table" : "definitions.db",
     "description" : "This is my first mod"
}
```
### Required keys
* main - a path to the JavaScript file to be executed when your mod is ran.
### optional keys
* name - A string representing the name of your mod. If none is specified, then the folder name is used instead. 

   NOTE: There is no expressed limit, but it is recommend to keep names shorter than 20 characters. 
* table - the list of definitions the mod depends on. 
* description - A brief description about the mod.

   NOTE: There is no expressed limit of characters, but the shorter the better. 
