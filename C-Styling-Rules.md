# C Styling Rules
###### Note: This is not a guide on how to write C programs. This is a list of styling rules that often differ from project to project. Things such as how to use guards have been omitted because all C programs should use guards, regardless of styling.

## Indentation

Tabs are 8 characters. This makes programs much easier to read. In some languages like HTML, it can make sense to use smaller tabs because every element means more indentation and slowly everything moves to the right. However in C, if you need more than 3 levels of indentation, your program probably has larger issues than tabs. Switch statements are the only exception to this. Using spaces for indentation is unacceptable, unless it's for aligning comments.

There should never be multiple statements on a single line:
```c
// bad
if (condition) statement;

// good
if (condition)
        statement;
```

Many swear by a specific method of curly bracket placement. This will likely be changed later, but for now 1TBS, Linux kernel, Stroustrup, and Allman are all acceptable ways of using curly brackets.

## Declarations

Global functions and variables should have descriptive names. Meanwhile, local variables should have short names. `i` is fine for a local counter.

All functions and variables use underscores in between words. It's much more readable than squishing it all together and then capitalising a few letters as if it's C#.
```c
// bad
static void MaximumScanLine(uint8_t Fontheight) {...}

// good
static void maximum_scan_line(uint8_t fontheight) {...}
```

One declaration per line:
```c

Constants should be in all caps.

## Blocks

Work in Progress
// bad
int var1, var2, var3;

// good
int var1;
int var2;
int var3;
```

When declaring a pointer, it is preferred that the asterisk is next to the variable name instead of next to the type.
```c
char *str;
```

It doesn't matter whether you use the typedef ints (`uint8_t`, `uint16_t`, `uint32_t`, etc.) or not, but try to retain consistency with the rest of the file. I personally prefer using the typedef ints because they're shorter.

## Spaces

Put a space after if, switch, for, while, do, commas, and on both sides of most  operators. No space in between function names and their parameters. The exceptions are unary operators, `sizeof`, `typeof`, `alignof`, `__attribute__`, `++`, `--`, `.`, and `->`.

There should never be trailing whitespace or spaces in front of tabs.

## Comments

Comments should explain what your code does, not how it does it. Code that is well-written will explain how it works on it's own. It's not required, but functions should have comments at the top explaining what they do. There are a lot of styles that are used for multi-line comments, but these are the preferred ones:

```c
/**
 *
 * This is the preferred copyright notice
 * style. It's also OK to use the normal
 * multi-line comment style, as shown below.
 *
 */

/*
 * This is the preferred
 * multi-line comment style. 
 */
```

Single-line comments should be written using `// comment` and not `/* comment */`.

## Macros

Macros that work like functions should be lowercase but all other macros should be in uppercase.

Try to limit usage of macros that work like functions. Use inline functions instead.