**`Stealth Element`** insert text data written in **`ref`** attribute into the place where the it is described.

`/*[tir:begin] ref="home.txt" [end]*/`


**`<Stealth Element>`** ::= <br>
  **`<Begin Word>`** ***ref="*** **`<Referece Path>`** ***"*** &nbsp;[ ***convert="base64"*** ] **`<End Word>`**

---

**`<Reference Path>`** ::= <br>
( **`<File Path>`** | **`<Configuration Value>`** | **`<Pipe Stream>`** )

---

**`<Configuration Value>`** ::= <br>
***#*** [ ***[*** **`<INI Section>`** ***]*** ] **`<INI Value>`**

---

**`<Pipe Stream>`** ::= <br>
***>*** **`<Shell Command>`**

---

[Back to the Top](Documents)