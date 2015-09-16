The scripting language is exceedingly simple. It's like lisp but not really (no concept of linked lists). It's just a semi-functional S-exp language that borrows a lot of concepts from lisps.

An atom is defined as the following:
  * `123`, `1e9`, `1.456` etc. (numbers - note that these are bound by the rules of [`parseInt`](http://nim-lang.org/strutils.html#parseInt,string) and [`parseFloat`](http://nim-lang.org/strutils.html#parseFloat,string))
  * `"some characters"` (\" and \\\\ are the only currently valid escapes)
  * `'symbol-name` (apostrophe is optional!)
  * `#345` (the number is an object ID)
  * `E_ERRORNAME` (not implemented yet)
  * `nil` (actually a symbol, but is bound to the nil value)

A list is defined as the following:
  * `(` atom atom ... atom `)`

Together, the kinds of atoms and list make up the eight fundamental data types: int, float, string, symbol, object, error, list, nil

Because lists are a data type and lists are also code, code is data.

Scripts can call builtins: `(builtin-name arg1 arg2 ...)` (there's a list of builtins somewhere around here)

Symbols are either builtin names or aliases for data. Here's an example of a builtin and a "bound" symbol:

```
(let ((x 3)) (echo x))
```

will send `3` to whoever evaluated the code. 

The following will not work:
```
(do (let ((x 3)) (echo x)) (echo x))
```

(`do` just evaluates its arguments and returns the results in a list)

Symbol binding is local, so we'll get an `E_UNBOUND` error.

Symbol resolution is done by the evaluator and argument evaluation is done by the builtins. Therefore, if code is never reached, then it is never evaluated, or checked for any kind of semantic errors.

Here are some shortcuts (with pitfalls):

  * `(obj:verb-name arg1 arg2 ...)` => `(verbcall obj "verb-name" (arg1 arg2 ...))`
  * `obj.prop-name` => `(getprop obj "prop-name")`

`obj`, `verb-name`, and `prop-name` in all of these cannot be expressions, they must be simple symbols. For example, the following will NOT work: 

  * `(parent obj).name` 
  * `(obj:(cat "verb-" "name"))`
  * `(obj.prop:verb argument)`
