# Python Argument Order Rule

## Overview
When calling a Python function, positional arguments must always come before keyword arguments.
If a positional argument appears after a keyword argument, Python raises a syntax error.

## Example
```python
def subtra(a, b):
	print(a - b)

subtra(5, b=2)   # valid, outputs: 3
subtra(a=5, 2)   # invalid, SyntaxError
```

## Why This Happens
Python processes function-call arguments from left to right.
Once a keyword argument is used, all remaining arguments must also be keyword arguments.

## Correct Alternatives
```python
subtra(5, 2)        # positional only
subtra(a=5, b=2)    # keyword only
subtra(5, b=2)      # mixed, valid because positional comes first
```

## Key Takeaway
Use this rule consistently:

1. Positional arguments first
2. Keyword arguments second

Following this order keeps function calls valid and easy to read.
# Function_Invocation_Rule
