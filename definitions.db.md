## Definition layout

* `type`:
  * `object`: 
    * contains other definitions
  * `member`: 
    * contains the definition of a single var
* `name`:
  * The name that will be used to reference this object/var
* `members`:
  * Only in `type: object`
  * Array of definitions
* `parent`:
  * Only in `type: member`
  * Path of target definition's parent
* `refType`:
  * Only in `type: member`
  * `var`:
    * Static link; will not be updated if original gets changed
  * `ref`:
    * Dynamic link; a function that returns the current value
  * `raw`:
    * Raw value; does not actually reference code
* `compiled`:
  * Only in `type: member`
  * Object that contains how to find the value in CC's code

## `compiled` layout

* `type`:
  * `fixed`:
    * unused
  * `select`:
    * iterates all AST nodes and checks if the `from` condition is matched
* `pattern`:
  * if `type: select` it contains the child of the matched AST node that contains the target value
* `from`:
  * Only in `type: select`
  * contains a condition that every AST node is matched against
  * `type`:
    * The type of the node as defined in the AST
  * `values`:
    * Array of subconditions
    * `name`:
      * The child of the current AST node which value is compared
    * `value`:
      * The value `name`is matched against
    * `type`:
      * Either `dynamic` or not existant
      * Defines if value depends on other definitions
      
## Adding you own definition

Adding you own definition is not easy and requires some knowlege of programming and javascript ASTs. If you still want to do it you can follow these steps:
1. Find your definition in CC's source code
    * For example if you want to add `cc.ig.events`to the defintions you have find `ig.pa` (v0.9.5-5)
2. Look for unique non-obfuscated codes/values/strings nearby or in the same block
    * You can easily recognice non-obfuscated values by they meaningfulnes (aGh is not, SET_TELEPORT_TIME is)
    * Strings are always non-obfuscated
    * You can use `CTRL + f` to check their uniqueness
    * In this example I chose `CHANGE_PLAYER_HP`
3. Input these values into the search algorithm which commented out in `ccloader/ccloader/js/acorn.js`
    * `pattern` is the non-obfuscated value found earlier
        * Don't forget escaped quotation marks when using a string as a non-obfuscated value
    * `searched` is the obfuscated value (only the last part, for example: `pa`)
    * `steps` defines how many layer of AST will be checked for each node
        * This should be as small as possible as it will in a n² of search time but sometimes has to be big to find anything
    * `depth` defines how many layer of AST will be searched once the node is found
        * This can be bigger since it is only used once but still has O(n²)
4. Restart the game and wait for results
    * Sometimes you have to enter `frame.contentWindow.reloadTables()` instead
    * If a message in the console says `undefined` after `searching` nothing was found and you have to return to step 3
    * Once found you will get two values: `pattern` and `value`
        * Now find the common path and remove it in order to optimize definitions
            * If you have `node.expression.left.object.property.name` and `node.expression.left.property.name`the common path would be `node.expression.left`
            * `pattern` would be `object.property.name` while `value` would be `property.name`
        * Note that `node.` always has to be removed
5. Input the values into definitions.db
    * Simply insert the values into the compiled structure
    * In order to find the `type` value you have to navigate `Found` (which is printed in your console) to you common path and then copy the `type` field
        * In this example `Found.node.expression.left.type` has the value `MemberExpression`
6. Restart the game and/or use `frame.contentWindow.reloadTables()`
    * As this whole procedure is time-consuming I would be happy if the results were sent to me
    * Enjoy