### Usage:
`ANTITEST <selector> [index=0]`
### Description
Tests if `selector` can be found in the current DOM. This will hang the application for 10 seconds to be sure it does not have a delay in loading in.

If `selector` can be located within the 10 seconds, an exception will be raised and the application will stop running.