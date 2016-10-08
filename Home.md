Welcome to the CCLoader wiki!

Definitions:

* `cc` (`object`):<br>Main object containing all rewritten vars.
* `cc.error` (`function`):<br>Same as throw.
* `cc.ig` (`object`):<br>An object containing most of the important vars. Not referencing `window.ig`.
* `cc.ig.define` ('function'):<br>Defines an Impact.js module.
* `cc.ig.modules` (`object`):<br>List of all loaded Impact.js modules.
* `cc.ig.gameMain` (`object`):<br>Main class of CrossCode.
* `cc.ig.entityList` (`object`):<br>List of all possible entities.
* `cc.ig.baseEntity` (`object`):<br>Base entity class.
* `cc.ig.events` (`object`):<br>List of all possible entities.
* `cc.ig.mapNameVarName` (`string`):<br>Varname of current map. Use `cc.ig.gameMain[cc.ig.mapNameVarName]` to access it.
* `cc.ig.playerInstance` (`function`):<br>Retrives the current player instance.
* `cc.sc` (`object`):<br>An object containing some vars. Not referencing `window.sc`.
* `cc.sc.playerModelInstance` (`object`):<br>The Playermodel.


# How to make a mod
Create a new folder named after your mod in the mods folder and add a mod.js as your main js-file. After that you can start modding!