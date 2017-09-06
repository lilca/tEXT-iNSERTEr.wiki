**`<Stealth tag>`** ::= <br>
  **`<Begining Word>`** ***ref="*** **`<Referece Path>`** ***"*** &nbsp;[ ***convert="base64"*** ] **`<Ending Word>`**
<br><br>

**`<Reference Path>`** ::= <br>
( **`<File Path>`** | **`<Configuration Value>`** | **`<Pipe Stream>`** )
<br><br>

**`<Configuration Value>`** ::= <br>
***#*** [ ***[*** **`<INI Section>`** ***]*** ] **`<INI value>`**
<br><br>

**`<Pipe Stream>`** ::= <br>
***>*** **`<Shell Command>`**