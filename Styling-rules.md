# Styling rules
While not a whole many strict rules will be written out, several styling rules will be established to avoid disputes, arguments, and edit wars.

## White-space
* The only allowed white space characters are space (`0x32`), tab (`0x09`), and line feed (`0x0A` aka `\n`).
  * Windows users should configure git to swap their line endings automatically
  * If other white space characters are needed they must be encoded (eg `\r` or `&nbsp;`)
* All lines must end with a new line (`\n`) and which must not be preceded by any white space
  * This means that lines of just spaces and/or tabs are forbidden
* Tabs may only appear at the start of a line
* Spaces may only follow tabs if the number of tabs is the same as the number that begin the preceding line