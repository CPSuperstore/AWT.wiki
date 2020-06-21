### Usage:
`WAITFOR <selector> [timeout=10] [check_interval=0.5]`

### Description
Waits for the specified selector to exist. Will raise an exception after `timeout` seconds if the element can not be found. Checks for the element every `check_interval` seconds