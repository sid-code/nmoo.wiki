I like to say this project is based on LambdaMOO, and while there are many superficial similarities, the ways in which most things are implemented are much different.

### Objects
* There are no negative indices for objects.

### Scripting
* Completely different architecture and langauge
  * Syntax is S-expressions, not Lua-based, see the scripting page for more info.
  * All code is data. Theoretically, parsed verb code could be stored in
    a property but that would be silly.
* Builtins are named differently and some aren't there. The scripting page will 
  have more on this.

### Object built-in properties
* "built-in property" in the context of nmoo means "property that is hardcoded." Here is the definition of the `MObject` datatype:

  ```nim
  MObject* = ref object
    id: ObjID
    world*: World
    isPlayer*: bool
    owner*: MObject
  
    props*: seq[MProperty]
    verbs*: seq[MVerb]
  
    parent*: MObject
    children*: seq[MObject]
  
    level*: int
    pubWrite*: bool
    pubRead*: bool
    fertile*: bool
    # (unimportant things)
  ```

  Anything not defined here is a stored in the `props` field of the object.