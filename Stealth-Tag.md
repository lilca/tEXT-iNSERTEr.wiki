**`Stealth Tag`** insert text data written in **`ref`** attribute into the place where the it is described.



**`<Stealth tag>`** ::= <br>
  **`<Begining Word>`** ***ref="*** **`<Referece Path>`** ***"*** &nbsp;[ ***convert="base64"*** ] **`<Ending Word>`**

---

**`<Reference Path>`** ::= <br>
( **`<File Path>`** | **`<Configuration Value>`** | **`<Pipe Stream>`** )

---

**`<Configuration Value>`** ::= <br>
***#*** [ ***[*** **`<INI Section>`** ***]*** ] **`<INI value>`**

---

**`<Pipe Stream>`** ::= <br>
***>*** **`<Shell Command>`**

---

[Back to the Top](Documents)
