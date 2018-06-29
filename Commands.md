# Commands

| command         | target                            |value                          | description                  | 
| ----------------|-----------------------------------|-------------------------------|------------------------------|
| Open            | host=..;port=..;codepage=<opt>;ssltype=<opt> | | open a telnet connection with the given options |
| KeyPress        |                                   | [key]                         | send a keypress signal       |
| KeyPressAndWait | timeout=n                         | [key]                         | send a keypress signal and wait for the screen being refreshed, specify the time to wait with the (optional) timeout property |
| Pause           | time in miliseconds               |                               | wait for some time...        |
| StoreText       | row=x;col=y                       | name of variable to store in  | get some text from the screen|
| Type            | id=n                              | value                         | type a value into the screenfield with the given number |
| TypePassword    | id=n                              | value                         | type a password into the screenfield with the given number and mask the log output ||
| VerifyAttribute | text=string                       | xnn                           | verify the attribute of an textfield, identified by the given text |
| VerifyText      | row=x;col=y                       | text                          | verify that a given text is located at the given position |
| WaitForText     | row=x;col=y;timeout=n             | text                          | wait until a specified text is visible at the given location |
| WaitForTextNotPresent | row=x;col=y;timeout=n       | text                          | wait until a specified text is not visible at the given location anymore, setup timeout in miliseconds |

# Keys

The following key references can be used for commands like "keyPress". The brackets are needed to specify a key, so use [enter] to press the enter key.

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
| F1             | [f1]        |
| F2             | [f2]        |
| F3             | [f3]        |
| >- F24         | [f24]       |

# Screen Attributes

| hex code | description             |
|----------|-------------------------|
| x20      | Normal                  |
| x21      | Reverse image           |
| x22      | High intensity          |
| x23      | High intensity, reverse image |
| x24      | Underscore              |
| x25      | Underscore, reverse image |
| x26      | Underscore, high intensity |
| x27      | Non-display             |
| x28      | Blink                   |
| x29      | Blink, reverse image    |
| x2A      | Blink, high intensity   |
| x2B      | Blink, high intensity, reverse image |
| x2C      | Blink, underscore       |
| x2D	   | Blink, underscore, reverse image |
| x2E	   | Blink, underscore, high intensity |
| x2F	   | Non-display             |
| x30	   | Column separator        |
| x31	   | Column separator, reverse image |
| x32	   | Column separator, high intensity |
| x33	   | Column separator, high intensity, reverse image |
| x34	   | Column separator, underscore |
| x35	   | Column separator, underscore, reverse image |
| x36	   | Column separator, underscore, high intensity |
| x37	   | Non-display             |
| x38	   | Column separator, blink |
| x39	   | Column separator, blink, reverse image |
| x3A	   | Column separator, blink, high intensity |
| x3B	   | Column separator, blink, high intensity, reverse image |
| x3C	   | Column separator, blink, underscore |
| x3D	   | Column separator, blink, underscore, reverse image |
| x3E	   | Column separator, blink, underscore, high intensity |
| x3F	   | Non-display              |