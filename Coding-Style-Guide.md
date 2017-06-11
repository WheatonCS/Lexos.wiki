
## PEP8 

_**This standard needs to be satisfied in order for your code to be merged into `master` branch**_ (this standard is checked by `flake8` with `pep8-naming` plugin)

PEP8 needs to be strictly followed, since it is the most comprehensive and widely accepted style for python community.

The original document of PEP8: https://www.python.org/dev/peps/pep-0008/.
A little more readable document: https://pep8.org/

Here is some of the highlights from PEP8:

* Naming:
  - Function (and method) names should be lowercase, with words separated by underscores: `def function_name()`
  - Local variable should be lowercase, with words separated by underscore: `local_variable = 1`
  - Constants are written in all capital letters with underscores separating words: `EXAMPLE_CONSTANTS = "constant string"`
  - Class names should normally use the CapWords convention: `class ExampleClass`

* Comment:
  - Each line of a block comment starts with a `#` and a single space. 
     **(do not use `"""` or `'''` for block comment, they are used for doc string)**
  - Inline comments should be separated by **at least two spaces** from the statement. They should start with a `#` and a **single space**. 

* max line length should be 79 char.
  - Want to see how to warp your long lines? see this: https://www.python.org/dev/peps/pep-0008/#indentation
  - Pycharm will help you to indent when you insert a line break in the middle of a line
  

## Variable Naming

### Avoid single-letter naming when you can:

YES :+1::
``` python
for index, element in enumerate(my_list):
    pass
```

NO :-1::
```python
for i, e in enumerate(l):
    pass
```

### DO NOT use function or type name as variable name:

YES :+1::
```python
def example(input_list):
    length = len(input_list)
```

NO :-1::
```python
def example(list):  # list is a type name
    len = len(list)   # len is a function name
```

### Specify your function input clearly:

YES :+1::
```python
def sort(unsorted_list):
    pass
def enable_files(file_ids):
    pass
```

NO :-1::
```python
def sort(l):
    pass
def enable_files(ids):
    pass
```

## Use Keyword Parameter

Typically using keyword parameter will make your code easy to understand:

YES :+1::
```python
generate_matrix(use_freq=True,
                token_type="by_gram",
                token_size=2)
```
NO :-1::
```python
generate_matrix(True, "by_gram", 2)
```

There is a few exceptions:

YES :+1::
```python
sin_of_x = sin(x)
```

NO :-1::
```python
sin_of_x = sin(value=x)
```
