**`Stealth Element`** insert text data written in **`ref`** attribute into the place where the it is described.
The value of `ref` attribute must be enclosed in double quotation. 

Example:`/*[tir:begin] ref="home.txt" [end]*/`

---

Syntax
===

**`<Stealth Element>`** ::=
  **`<Begin Word>`** ***ref="*** **`<Referece Text>`** ***"*** &nbsp;[ ***convert="base64"*** ] **`<End Word>`**

___

**`<Reference Text>`** ::=
( **`<File Path>`** | **`<Configuration Value>`** | **`<Pipe Stream>`** )

---

**`<Configuration Value>`** ::=
***#*** [ ***[*** **`<INI Section>`** ***]*** ] **`<INI Value>`**

---

**`<Pipe Stream>`** ::=
***>*** **`<Shell Command>`**

---

Begin Word & End Word
===

The begin word & the end word are defined for each file suffix, default is as follows:

|Suffix|Begin Word|End Word|
|------|----------|--------|
|cfg   |;[tir:begin]|[tir:end];|
|htm(l) svg xml|<!--[tir:begin]|[tir:end]-->|
|sh rb py r|#[tir:begin]|[tir:end]#|
|other(e.g. c)|/*[tir:begin]|[tir:end]*/|

They are changed using config file. (See [Config File](Config_File))

---

Attributes
===

ref

convert

---

[Back to the Top](Documents)