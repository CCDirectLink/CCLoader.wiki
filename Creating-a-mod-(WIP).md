### Basics
For a mod to be recognized, it needs to be stored in a folder. 

# Folder Structure

### Folder Naming
This is conventionally the name of the mod lowercased with spaces replaced with dashes. 

### Folder Contents
The bare minimum is a configuration file and JavaScript file.

### Creating the configuration file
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

