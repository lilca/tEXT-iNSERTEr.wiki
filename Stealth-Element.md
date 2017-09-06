**`Stealth Element`** insert text data written in **`ref`** attribute into the place where the it is described.
The value of `ref` attribute must be enclosed in double quotation. 

Example
`/*[tir:begin] ref="home.txt" [end]*/`

---

The syntax of **`Stealth Element`** is the flow:

---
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