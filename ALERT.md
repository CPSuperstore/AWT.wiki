### Usage:
`ALERT [action=accept]`

### Description:
Handles the alert box which is currently on screen. If `action` is set to `accept`, the "OK" button will be clicked, otherwise, the alert will be dismissed (makes no difference in practice)

*Note*: Raises an exception if there is no alert box on screen when this command is called