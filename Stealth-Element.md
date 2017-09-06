**`Stealth Element`** insert text data written in **`ref`** attribute into the place where the it is described.



**`<Stealth Element>`** ::= <br>
  **`<Start Tag>`** ***ref="*** **`<Referece Path>`** ***"*** &nbsp;[ ***convert="base64"*** ] **`<End Tag>`**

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
