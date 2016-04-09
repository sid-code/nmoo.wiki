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
  * Moreover, the whole naming convention is different. Use `lisp-names`, not `c_names`.

### Setting the `owner` property on objects.

This is quite a minor change, but an important one. The `owner` property on objects can be set, but it has a side effect. See [this commit](https://github.com/sid-code/nmoo/commit/425c5c8f0e40782b200a332baa7165b6f8bc4e70) for more information.