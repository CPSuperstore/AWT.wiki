### Usage:
`IMPORT <path> <alias>`

### Description
Imports all of the blocks from the `.awh` file located at `path`. The module is imported under the name `alias`. The path will be relative to the initial file which is run

To reference a block contained within the imported module, simply issue the command `alias`.`blockname`, followed by the necessary arguments to execute the block separated with spaces

### Example Code
The following AWT examples show this command in action:
- [importTest.awt](https://github.com/CPSuperstore/AWT/blob/master/examples/importTest.awt)
- [importTest.awh](https://github.com/CPSuperstore/AWT/blob/master/examples/importTest.awh)
