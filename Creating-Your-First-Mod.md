## Getting Started

Before you can write your first mod you will need to go trough a few steps.

## Basics

Your mod needs to be stored in a folder inside `assets/mods` in order to be recognized by CCLoader.

### Mod Folder Naming Convention

All mod folders should be in lowercase with spaces replaced with dashes.

### Creating Your Mod's Folder

Create a folder with the following files:
- `mod.js` - This file will contain the core code of your mod.
- `package.json` - This file contains configuration data of your mod.

## Configuration File

After you have successfully created your mod folder and files it's time to configure your mod so it loads.

Open `package.json` paste the code below into the file.

```js
{
     "main" : "mod.js",
     "name" : "First Mod",
     "table" : "definitions.db",
     "description" : "This is my first mod"
}
```

More information about the configuration file can be found in [confguration file](https://github.com/CCDirectLink/CCLoader/wiki/Configuration-File) page.

## Your Mod Code

You are almost done with your first mod, copy the code below and save it into `mod.js`.

```js
if(!cc) {
    throw "CCLoader is required for this mod.";
}

alert('Hello CC! This is my first mod!');
```

Now it is time to see if your mod works. Launch CrossCode.
Congratulations you just wrote your first mod!