### Usage:
`BLOCK <name> [args]...`

### Description
Defines a reusable block of code which is referenced by `name`. The args are variables which can be accessed only in the scope of that block by the name of the argument. Default values can be assigned via `arg=value`. To close a block, simply issue the command `ENDBLOCK`

### Example Code
The following AWT examples show this command in action:
- [blockTest.awt](https://github.com/CPSuperstore/AWT/blob/master/examples/blockTest.awt)
- [importTest.awt](https://github.com/CPSuperstore/AWT/blob/master/examples/importTest.awt)
- [importTest.awh](https://github.com/CPSuperstore/AWT/blob/master/examples/importTest.awh)