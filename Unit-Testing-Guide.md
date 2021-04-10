## Lexos Unit Testing Guide

A unit-test is a way of testing a unit - the smallest piece of code that can be logically isolated in a system.

For Lexos, these units are our functions. 

This testing helps us isolate what is broken in our application in order to fix it faster.

```assert handle_gutenberg(text="") == ""```

This is a simple example of a line in our unit tests that checks the expected output of a function when we pass it an empty string.

For this function to be behaving as we intend it, we expect the output of this case to also be an empty string.

If a programmer edits the handle_gutenberg function to return a ```False``` instead of the empty string, the unit tests would fail as other functions in Lexos rely on handle_gutenberg to return a string. 

This would then alert the programmers that the functionality of handle_gutenberg was modified.

### Checking if your branch is passing the unit-tests