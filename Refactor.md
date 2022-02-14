#Refactor
_Aliases_: **Reformat**

**Refactor** is used to convert some code to a compact and well indented codeblock.

It can also just check some code and try to guess what language it is.

Use **checklanguage** or **reformat _analyze_** to just check the language.


The supported languages are: C++, C#, Java, Javascript, and Python.


The command will check the last message that looks like code. Or can check the last message of a specific user (passed as parameter) or a message that was replied to.


## Parameters
**Refactor** 🡆 Find the last posted lines of code and reformat them.<br/>
**Refactor** _user_ 🡆 Find the last posted lines of code by the specified _user_ and reformat them.<br/>
**Refactor** analyze 🡆 Find the last posted lines of code and checks what it is the probable language.<br/>
**Refactor** _user_ analyze 🡆 Find the last posted lines of code by the specified _user_ and checks what it is the probable language.<br/>
**Refactor** _user_ replace 🡆 Find the last posted lines of code by the specified _user_ and reformat them, the original message will be removed<br/>

_only [admins](https://github.com/United-Programming/UPBot/wiki/AdminRoles) can use this replace option._<br/>
Valid words for _replace_: rep, repl, replace, remove, change, substitute, destroy, delete


## Authorization
Refactor can be disabled or authorized to everybody or just [admins](https://github.com/United-Programming/UPBot/wiki/AdminRoles).
The _replace_ option is limited to Admins.

## Examples

![Unformatted Code](https://github.com/United-Programming/UPBot/blob/master/Images/Unformatted%20code.png)

![Formatted Code](https://github.com/United-Programming/UPBot/blob/master/Images/Formatted%20code.png)
