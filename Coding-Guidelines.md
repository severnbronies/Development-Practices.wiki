# Coding guidelines
Listed here are the rules, guidelines and best practices to use. These help insure code is consistent for all the developers.
All rules **must** be followed, and pull requests that violate the rules will be rejected. Guidelines and best practices do not have to be adhered to, but code reviewers may still reject code they think violates they without due reason.

## White-space Rules
* The only allowed white space characters are space (`0x32`), tab (`0x09`), and line feed (`0x0A` aka `\n`).
  * Windows users should configure git to swap their line endings automatically
  * If other white space characters are needed they must be encoded (eg `\r` or `&nbsp;`)
* All lines must end with a new line (`\n`) and which must not be preceded by any white space
  * This means that lines of just spaces and/or tabs are forbidden
* Tabs may only appear at the start of a line
* Spaces may only follow tabs if the number of tabs is the same as the number that begin the preceding line