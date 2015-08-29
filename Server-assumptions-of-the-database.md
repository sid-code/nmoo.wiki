The server assumes several things about the database. The list of things inevitably grows so I'll try to document it here.

  * #0 is a built-in object that the server allows the database to use
  * The global symbol table should map the symbol `$nowhere` to an object that has contents.