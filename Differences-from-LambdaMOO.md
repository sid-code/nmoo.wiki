I like to say this project is based on LambdaMOO, and while there are many superficial similarities, the ways in which most things are implemented are much different.

### Objects
* There are no negative indices for objects.
* There are no object "classes", like `$room` or whatever. These can be easily 
  implemented by creating a global symbol table that's used as the base of every
  verb call and modifying the `query` proc to allow it as well. Symbols in this
  table such as `$room` will point to the generic room object. However, doing so
  is not much of a priority right now.

### Scripting
* Completely different architecture and langauge
  * Syntax is S-expressions, not Lua-based
    * The scripting language is NOT a dialect of lisp, however
  * All code is data. Theoretically, "compiled" verb code could be stored in
    a property but that would be silly.
  * No VM, only (sort of) graph reduction
    * This severely limits concurrence, but I will implement a reactor-based
      evaluator so you can schedule asynchronous tasks.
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