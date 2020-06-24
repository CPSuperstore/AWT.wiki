### Usage:
`SETDATE <selector> <date> [index=0]`

### Description
Sets the date of a date input to `date` of the element which matches the specified selector. Using any text input method other than this one will not work on a date selector.

The `date` must me in the format `YYYY-MM-DD`. The delimiters for the date may be any of the following characters, with an example for the date June 24th, 2020:
- `-` - `2020-06-24`
- `/` - `2020/06/24`
- *No delimiter* - `20200624`