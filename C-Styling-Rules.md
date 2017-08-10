# C Styling Rules

This page is a work in progress. Once we finish the rules, we'll convert over the styling to the new one and start enforcing it. Until then, as long as your code is fairly readable, works, and has size-8 tabs, it's acceptable.

## Indentation

Tabs are 8 characters. This makes programs much easier to read. In some languages like HTML, it can make sense to use smaller tabs because every element means more indentation and slowly everything moves to the right. However in C, if you need more than 3 levels of indentation, your program probably has larger issues than tabs. Switch statements are the only exception to this. Using spaces for indentation is unacceptable, unless it's for aligning comments.

There should never be multiple statements or assignments on a single line.