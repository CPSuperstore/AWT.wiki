### Usage:
`SWITCH <condition> <positiveAction> [negativeAction=null]`

### Description
Evaluates `condition`, and executes `positiveAction` if the condition evaluates to `true`, or `negativeAction` if both the `negativeAction` is defined and the condition evaluates to `false`

Accessing variables in the memory heap do not need to be surrounded with `${` and `}`. Supports all Python unary and binary operators.