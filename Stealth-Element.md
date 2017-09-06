**`Stealth Element`** insert text data written in **`ref`** attribute into the place where the it is described.



**`<Stealth Element>`** ::= <br>
  **`<Start tag>`** ***ref="*** **`<Referece Path>`** ***"*** &nbsp;[ ***convert="base64"*** ] **`<End tag>`**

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
