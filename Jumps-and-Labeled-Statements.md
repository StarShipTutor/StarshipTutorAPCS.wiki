## Jumps and Labeled Statements

The keywords break, continue and return cause the execution to jump to another location in the code.

A line of code can be tagged with a label 

```
codeLabel:
```

## Break

When the break keyword is encountered execution jumps to the end of the innermost containing while, do, for or switch statement. If the break keyword is followed by a label then execution continues at the labeled line in the code.

```
break codeLabel; // Jump to labeled line of code

... // Intervening code will not be executed.

codeLabel: // Labeled line of code
```

## Continue

## Return

