**This is older material serving as a place holder until this page can be updated.**

# Lexos Back-End Developers Guide

## Table of Contents

* [Introduction](#introduction)
* [Switching between Versions of Lexos](#toggling-between-versions-of-lexos)
* [The Flask Session](#the-flask-session)
* [The Flask Request Object](#the-flask-request-object)
# [Structure of the Flask App](#structure-of-the-flask-app)

## Introduction to the Back End

Lexos was initially developed in Python 2.7, and, as of version 3.2 has switched to Python 3.x. It uses the [Flask](http://flask.pocoo.org/) web framework. Flask sets up a local server and handles processing tasks, including the rendering of HTML templates and the sending and receiving of http requests to and from the client.

## Switching between Versions of Lexos

It is possible to run both Lexos 3.1 and Lexos 3.2 on the same machine. How you do it depends on which version of Anaconda you have downloaded. If you have downloaded the Python 2.7 version of Anaconda and wish to run Lexos 3.2, you will need to perform the following steps:

1. Switching to the Python 3 environment.

`$ conda create -n py36 python=3.6 anaconda`

You can use any name you want in place of "py36".

2. Activate the environment.

`**Linux, OS X:** source activate py36`

`**Windows:** activate py36`

To de-activeate the environment so that you can run Lexos 3.2 or greater, use `deactivate py36` or `source deactivate py36`.

You can see what environments you have with `conda info --envs`. You can see what Python version the active environment is using with `python --version`.

You should have access to all default Anaconda packages, but you may have to install individual dependencies for the Python 3 environment. 

If you are running Anaconda with Python 3.x, the procedure is the same, except that you will create an environment for Python 2.7. Adjust the commands above accordingly.

Note that Lexos creates a `cache` folder in your `/tmp/` directory (`~\AppData\Local\Temp\USERNAME` in Windows). This may cause errors when you switch between versions of Lexos. Scrubber, for instance, is known to fail. You may need to delete this directory before launching Lexos when switching between versions. 

## The Flask Session

When Lexos is first run, Flask establishes a session cookie to handle information about the user's workspace. This cookie holds values that can be accessed from both the front end and the back end by means of the `session` variable. Lexos uses the `session` cookie for the following purposes:

- To cache user's options and other information.
- To send default information to the front end. Lexos defaults can be found in `Lexos/lexos/helpers/constants.py`.

The `session` variable functions like a Python dictionary. Hence `session["option"]` will access the value of the specified option in the session.

The session can be renewed by calling `session_function.init()`.

When a user enters information through front-end form field, this is sent to the back end through the Flask `request` object. Information in the `request` object can be accessed in a variety of ways:

- `request.method`: returns methods of the request, typically `POST` or `GET`;
- `request.form`: returns a dict containing the name each form field mapped to its value;
- `request.form.getlist`: returns a dict containing the name each form field mapped to multiple values (if there is more than one);
- `request.file`: returns a dict containing the id of each file in an HTML file input submission;
- `request.json`: returns a json object typically containing the same information as `request.form`. It is generally sent from an Ajax request.

For a complete set of properties in the Flask `request` object, see [Accessing Request Data](http://flask.pocoo.org/docs/0.12/quickstart/#accessing-request-data) in the Flask documentation.

In Lexos 2, most Lexos tools required the user to submit the form, which sent the form data to the back end and then triggered a page refresh with the back-end response. In Lexos 3, some features have been transfered to Ajax functions, which send data to return a response to the front end without the need for a page refresh.

## Structure of the Flask App

The main `Lexos` folder contains a file (currently called `lexos_core.py`, but that will likely change) that runs the app with the command `python lexos_core.py`. All other files for the app are in the `lexos` folder. This contains the file `application.py`, which sets up the application environment. It also contain the `config.cfg`, which is used to set configuration settings such as [`LOCAL_MODE`](https://github.com/WheatonCS/Lexos/wiki/Front-End-Developers-Guide#using-local-mode). The `lexos` folder contains the following subfolders:

- `/helpers`: Contains Lexos constants and small general functions
- `/interfaces`: Contains the main Python code for each of the Lexos tools
- `/managers`: Contains Python code for the large data management features
- `/processors`: Contains modular logic for each of the Lexos tools
- `/resources`: Contains files used to create rule sets for Scrubber
- `/static`: Contains CSS, Javascript, and fonts
- `/templates`: Contains the HTML template files for displaying each of the Lexos tools

## Tips for Back End Programming

### <a name='string-manipulation'></a>String Manipulation

Play with the `join` and `split` functions before you deal with strings. Small changes in the use of these functions can make a significant difference in runtime efficiency.

For example use:
```python
str = ''.join[list]
```
Instead of:
```python
str = ''
for element in list:
    str += element
```

### <a name='csv-files'></a>Comma-Separated Value (CSV) and Tab-Separated Value (TSV) Files

To create a comma-separated-value (csv) file:
```python
rows = [','.join[row] for row in matrix] # Use '\t' for tabs
csv = '\n'.join[rows]
```

Note that DataTables can produce CSV and TSV files entirely on the client side, but this should only be done when the entire table is held in the DOM (i.e. without server-side processing).

### <a name='manipulating-lists'></a>Manipulating Lists

Consider using the `filter` and `map` functions, the `*` operator, and in-line `for` loops when dealing with lists.

For example use:

```python
list = map(lambda element: element[:50], list)
```
  Instead of:

```python
for i in range(len(list)):
  list[i] = list[i][:50]
```

When you initialize the list, use `*` rather than a `for` loop (this is not used that often). For example use:

```python
empty_list = [0] * Len_list
```
Instead of:

```python
emptyMatrix = []
for _ in LenMatrix:
  emptyMatrix.append(0)
```

### Use `try`, `except` rather than `if`, `else`

For example use:

```python
try:
  dict[i] += 1
except KeyError:
  dict[i] = 1
```
Instead of:

```python
if i in dict:
  dict[i] += 1
else:
  dict[i] = 1
```

Use:

```python
try:
  os.makedir(path)
except:
  pass
```
Instead of:

```python
if os.path.isdir(path)
  pass
else:
  os.makedir(path)
```

When using `except` to do complicated jobs, as a general rule, you should specify the error type (`KeyError`, `ValueError`, etc.) explicitly.

### <a name='handling-matrices'></a>Use of Numpy arrays or dicts for matrices

Use `np.array` or `dict` instead of Python lists. Our current code cold use some greater adoption of this technique. More information can be found in [this tutorial](http://wiki.scipy.org/Tentative_NumPy_Tutorial).

Use:

```python
for element in npArray.flat():
  print element
```
Instead of:

```python
for row in pythonList:
  for element in row:
      print element
  ```

### <a name='temporary-functions'></a>Use `lambda` to create a temporary functions

Use:

```python
sortedList = sorted(ListofTuples, key=lambda tup: tup[n])
```
Instead of:

```python
def sortby(somelist, n):
  nlist = [(x[n], x) for x in somelist]
  nlist.sort()
  return [val for (key, val) in nlist]
sortedList = sortby(ListofTuples, n)
```

### <a name='performance-optimization'></a>Performance optimization

Read [this](https://wiki.python.org/moin/PythonSpeed/PerformanceTips) for tips on how to optimize performance.

To time your code, try this:

```python
from datetime import datetime
startTime = datetime.now()
print("Do something")
print datetime.now() - startTime
```

### <a name='character-encoding'></a>Character Encoding

Not currently deployed, but possibly useful for character encoding detection: [http://ftfy.readthedocs.io/en/latest/#a-note-on-encoding-detection](http://ftfy.readthedocs.io/en/latest/#a-note-on-encoding-detection), as well as correcting improperly encoded Unicode.
