## Definition layout:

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

## `compiled` layout:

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
      