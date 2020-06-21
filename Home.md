Welcome to the AWT wiki!

This wiki is here to explain each and every AWT command.

Note that any line which starts with the octothorpe character (#) is ignored by the interpreter.

Commands are entered with the command name, followed by parameters separated by spaces. If an argument contains multiple spaces, surround it with quotes (single or double works just the same).

Note that all elements are selected by CSS selectors. See [This Article](https://www.w3schools.com/cssref/css_selectors.asp) for more information on CSS selectors.

All commands which need to select an element have 2 arguments (not necessarily beside each other). `<selector>` is the actual CSS selector of the element to select. `[index=0]` is the index of the element to select in the event the selector returns multiple elements. Default is `0` (the first element).

The syntax for arguments is as follows:
| Example | Description |
|---------|-------------|
| `command` | The literal text to put at this position |
| `<argument>` | A mandatory argument |
| `[argument=default]` | An optional argument followed by the value which is used if the argument is not specified |

Surround the name of any variable in the memory heap with `${` and `}` to replace it with the value of the variable.
