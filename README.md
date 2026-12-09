![](assets/images/thumbnail.png)

> Have you heard of [MermaidJS](https://mermaid.js.org/)? This project is inspired by it!

# ~Aventurine | Build Clean Structograms from Code

_Aventurine_ lets you build, export, and share beautiful structograms from C-style source code. The syntax is flexible enough to display ordinary prose, pseudocode, or code-like statements, and it supports inline LaTeX inside process text.

This was one of my very first project back in ELTE. Back then, there was a course in which you need to submit "structograms" as documentation along side your programming assignment. This would have been a non-issue except for the fact that your options for producing these diagrams were very limited. The simpliest and most tedious choice was to draw them by hand. And yes, it was possible for your assignment to be complex enough to require multiple diagrams.

As a CS student, I could not help but think that there had to be a better way to do this. The idea was to generate these diagrams from pseudocode, just like how MermaidJS works.

Under the hood, I had to build a lexer, parser and ASTs to ensure that the structure of the psuedocode input is preserved.

## ~Syntax

Most input is arbitrary. Outside recognized syntax blocks, everything before a terminating semicolon is displayed as process text.

Only `if` / `else`, `for`, `while`, `do` / `while`, declarations followed by brace-delimited bodies, and balanced parentheses or braces are parsed structurally. Inline LaTeX is supported between single dollar signs.

`//` starts a comment, so the remaining text on that line is ignored.

### ~Process

Any free-form text becomes a process when it ends with a semicolon.

**Pattern**

```text
#;
```

![](assets/images/examples/process0.png)

**Examples 1**

```text
total = price * quantity;
```

![](assets/images/examples/process1.png)

```text
Send invoice to customer;
```

![](./assets/images/examples/process2.png)

### ~If / else

Conditions and process text are free-form. The `else` branch is optional.

**Pattern**

```text
if (#1) {
  #2;
} else {
  #3;
}
```

![](./assets/images/examples/branch0.png)

**Examples**

```text
if (score >= 50) {
  result = pass;
} else {
  result = retry;
}
```

![](./assets/images/examples/branch1.png)


```text
if (order is paid) {
  Prepare shipment;
} else {
  Request payment;
}
```

![](./assets/images/examples/branch2.png)

### ~For loop

The parser preserves any loop expression placed between the parentheses.

**Pattern**

```text
for (#1) {
  #2;
}
```

![](./assets/images/examples/for0.png)

**Examples**

```text
for (i = 0; i < 5; i = i + 1) {
  total = total + i;
}
```

![](./assets/images/examples/for1.png)


```text
for (each item) {
  Add item to total;
}
```

![](./assets/images/examples/for2.png)


### ~While loop

The condition is checked before the body and may contain free-form text.

**Pattern**

```text
while (#1) {
  #2;
}
```

![](./assets/images/examples/while0.png)

**Examples**

```text
while (items > 0) {
  items = items - 1;
}
```

![](./assets/images/examples/while1.png)


```text
while (queue has items) {
  Process next item;
}
```

![](./assets/images/examples/while2.png)


### ~Do / while loop

The body runs before the condition. A trailing semicolon is required.

**Pattern**

```text
do {
  #1;
} while (#2);
```

![](./assets/images/examples/dowhile0.png)


**Examples**

```text
do {
  items = items - 1;
} while (items > 0);
```

![](./assets/images/examples/dowhile1.png)


```text
do {
  Ask for confirmation;
} while (answer is missing);
```

![](./assets/images/examples/dowhile2.png)


### ~Function

Any declaration followed by a brace-delimited body is treated as a function.

**Pattern**

```text
#1 #2(#3) {
  #4;
}
```

![](./assets/images/examples/fn0.png)

**Examples**

```text
int add(int x, int y) {
  result = x + y;
}
```

![](./assets/images/examples/fn1.png)


```text
workflow prepare(order) {
  Validate order;
  Pack order;
}
```

![](./assets/images/examples/fn2.png)


### ~Inline LaTeX

Dollar-delimited LaTeX can appear anywhere inside free-form process text.

**Pattern**

```text
$$$#$$$;
```

as well as

```text
$#$;
```

![](./assets/images/examples/tex0.png)


**Examples**

```text
formula = $$$x^2 + y^2$$$;
```

![](./assets/images/examples/tex1.png)


```text
sequence = $a_1 + a_2 + a_3$;
```

![](./assets/images/examples/tex2.png)
