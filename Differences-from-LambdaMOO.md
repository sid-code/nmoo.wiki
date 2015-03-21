I like to say this project is based on LambdaMOO, and while there are many superficial similarities, the ways in which most things are implemented are much different.

### Objects
* There are no negative indices for objects.
* There are no object "classes", like `$room` or whatever. These can be easily 
  implemented by creating a global symbol table that's used as the base of every
  verb call and modifying the `query` proc to allow it as well. Symbols in this
  table such as `$room` will point to the generic room object

### Scripting
* Completely different architecture and langauge
  * No VM, only (sort of) graph reduction
* Builtins are named differently and some aren't there. The scripting page will 
  have more on this
