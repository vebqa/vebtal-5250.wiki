Commands

| command         | target                            |value                          | description                  | 
| ----------------|-----------------------------------|-------------------------------|------------------------------|
| Open            | host=..;port=..;codepage=<opt>;ssltype=<opt> | | open a telnet connection with the given options |
| KeyPress        |                                   | [key]                         | send a keypress signal       |
| KeyPressAndWait |                                   | [key]                         | send a keypress signal and wait for the screen being refreshed |
| Pause           | time in miliseconds               |                               | wait for some time...        |
| StoreText       | row=x;col=y                       | name of variable to store in  | get some text from the screen|
| Type            | id=n                              | value                         | type a value into the screenfield with the given number |
| TypePassword    | id=n                              | value                         | type a password into the screenfield with the given number and mask the log output ||
| VerifyAttribute | text=string                       | xnn                           | verify the attribute of an textfield, identified by the given text |
| VerifyText      | row=x,col=y                       | text                          | verify that a given text is located at the given position |
| WaitForText     | row=x,col=y                       | text                          | wait until a specified text is visible at the given location |
| WaitForTextNotPresent | row=x,col=y                 | text                          | wait until a specified text is not visible at the given location anymore |

Keys

| description    | reference   |
|----------------|-------------|
| ATTENTION      | [attn]      |
| SYSTEM_REQUEST | [sysreq]    |
| RESET          | [reset]     |
| CLEAR	         | [clear]     |
| HELP           | [help]      |
| PG_UP	         | [pgup]      |
| PG_DOWN        | [pgdown]    |
| ROLL_LEFT      | [rollleft]  | 
| ROLL_RIGHT     | [rollright] |
| FIELD_EXIT     | [fldext]    |
| FIELD_PLUS     | [field+]    |
| FIELD_MINUS    | [field-]    |
| BOF            | [bof]       |
| ENTER	         | [enter]     |
| HOME           | [home]      |
| INSERT         | [insert]    |
| BACKSPACE      | [backspace] |
| BACKTAB        | [backtab]   |
| UP             | [up]        |
| DOWN           | [down]      |
| LEFT           | [left]      |
| RIGHT          | [right]     |
| DELETE         | [delete]    |
| TAB            | [tab]       |
| EOF            | [eof]       |
| ERASE_EOF      | [eraseeof]  |
| ERASE_FIELD    | [erasefld]  |
| F1             | [pf1]       |