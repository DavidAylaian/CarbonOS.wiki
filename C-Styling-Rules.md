# C Styling Rules
The quality of one's code is not just in how well it works but also in its readability. Trying to decipher poorly-written code is a waste of time for other contributors, so please follow these styling rules:

### Be Consistent.
Look at the style of the code surrounding yours and try to make it as similar as possible. As said in the [Android Code Style for Contributors](https://source.android.com/source/code-style):

> "The point of having style guidelines is to have a common vocabulary of coding, so people can concentrate on what you're saying, rather than on how you're saying it. We present global style rules here so people know the vocabulary, but local style is also important. If the code you add to a file looks drastically different from the existing code around it, it throws readers out of their rhythm when they go to read it. Try to avoid this."

### Use size 8 tabs for indentation.
No spaces, please.

### Name things well.
One letter names are only allowed for variables that are counters (for example, in a `for` loop).

### Eliminate redundant code.
There should be no unused variables or obvious inefficiencies.

### Add a space between keywords and parameters.
```c
if (condition) { ... }   // good
if(condition) { ... }    // bad
```
### Add a space after parameters if there is more code on the same line.
```c
if (condition) { ... }   // good
if (condition){ ... }    // bad
```

### Items separated by commas should have spaces between them.
```c
int list[3] = {1, 2, 3}; // good
int list[3] = {1,2,3};   // bad
```

### There shouldn't be a space between function names and their parameters.
```c
printf("some text");	// good
printf ("some text");	// bad
```

### Includes should be in alphabetical order.
Also, try to include all of the header files you'll be using code from, even if another header already includes it.