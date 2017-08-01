# Lexos Front-End Developers Guide

## Table of Contents

* [Introduction](#introduction)
* [Using Local Mode](#using-local-mode)
* [Jinja Templates](#jinja-templates)
* [Javascript](#javascript)
* [Styling](#styling)
* [Flyout Menus](#flyout-menus)
* [Tooltips and Popovers](#tooltips-and-popovers)
* [Bootstrap Modals and Error Messages](#bootstrap-modals-and-error-messages)
* [Handling User Interactions with Ajax](#handling-user-interactions-with ajax)
* [Serialising Form Data](#serialising-form-data)
* [DataTables](#datatables)
* [_In the Margins_](#in-the-margins)
* [Notes on Individual Screens](#notes-on-individual-screens)
* [Introduction to the Back End](#introduction-to-the-back-end)
* [Tips for Back End Programming](#tips-for-back-end-programming)
* [Git/GitHub Tips](#tips-for-git-and-github)

## Introduction

Lexos 3 is built on the the [Bootstrap 3](http://getbootstrap.com/) framework, which provides ready-to-use HTML, CSS, and Javascript components to give the website a consistent look. Although Lexos features have largely been converted to Bootstrap code as of Lexos 3.0, there are still a few legacy features implemented previously.

The Bootstrap CSS and Javascript files are loaded in the `base.html` template. Wherever possible, other external libraries have been selected for their Bootstrap compatibility. A major exception if [jQuery UI](https://jqueryui.com/), which is required by, and only loaded by, the Wordcloud and Multicloud tools.

As much as possible, Javascript has been written in jQuery 2.x, and developers should try to maintain this practice wherever possible. Some features were found not to work with jQuery 3.x.

**Important:** Bootstrap requires jQuery and must therefore be loaded after it. In addition, jQuery UI must be loaded before Bootstrap so that Bootstrap's styles can override styles with the same name initially set by jQuery UI. 

## Using Local Mode

By default, Lexos will try to load external stylesheets and Javascript, including jQuery, jQuery UI, and Bootstrap, from content delivery networks (CDNs). However, Lexos can be configured to load these resources from local copies. To do this, open `Lexos/config.cfg` and set `LOCAL_MODE = TRUE`.

In the template file, `LOCAL_MODE` is managed by code like this:

```html
{% if config['LOCAL_MODE'] == True %}
<script type="text/javascript" src="{{ url_for('static', filename='node_modules/jquery/dist/jquery.min.js') }}?ver={{version}}"></script>
{% else %}
<script type="text/javascript" src="http://code.jquery.com/jquery-2.2.4.min.js"></script>
{% endif %}
```

If you find that resources are not being loaded, you may not have installed them in your local copy of Lexos. Instructions for doing that can be found in [Javascript Library Maintenance](https://github.com/WheatonCS/Lexos/wiki/Javascript-Library-Maintenance).

## Jinja Templates

The Lexos template files use the [Jinja2 templating system](http://jinja.pocoo.org/docs/2.9/) that comes bundled with Flask. The Jinja documentation should be consulted directly for guidance.

Lexos back-end functions should pass two important variables to the template when a page is rendered: `itm` and `numActiveDocs` These variables provide the current page name to the _In the Margins_ component and the number of active documents in the user's session to client-side Javascript.

## Javascript

Javascript libraries are loaded from CDN by default or from the `/static/lib` if Lexos is in local mode. This generally takes place in `base.html` using code like the following (which loads jQuery):

```html
<!-- === jQuery Core === -->
{% if config['LOCAL_MODE'] == True %}
<script type="text/javascript" src="{{ url_for('static', filename='lib/jquery/jquery-2.2.4.min.js') }}?ver={{version}}"></script>
{% else %}
<script src="https://code.jquery.com/jquery-2.2.4.min.js"></script>
{% endif %}
```

Some Javascript libraries are only loaded for selected tools:

```html
<!-- === Load jQuery UI only for selected pages === -->
{% set needs_jQuery_ui = ['wordcloud', 'multicloud'] -%}
{% if active_page in needs_jQuery_ui %}
    {% if config['LOCAL_MODE'] == True %}
    <link rel="stylesheet" href="{{ url_for('static', filename='lib/jquery-ui-1.11.4/jquery-ui.theme.min.css') }}?ver={{version}}">
    <script type="text/javascript" src="{{ url_for('static', filename='lib/jquery-ui-1.11.4/jquery-ui.min.js') }}?ver={{version}}"></script>
    {% else %}
    <link rel="stylesheet" href="https://code.jquery.com/ui/1.11.4/themes/smoothness/jquery-ui.css">
    <script src="https://code.jquery.com/ui/1.11.4/jquery-ui.js"></script>
    {% endif %}
{% endif %}
```

Further pages can be added by including the `active_page` value listed at the top of the template to the list of pages set at the top of this code block.

Javascript files specific to Lexos are are loaded from the `static/js` folder.

## Styling

Bootstrap provides pre-defined colour classes, as well as the `btn` class to convert links into buttons. These pre-defined classes are similar to, but not precisely the same as the Lexos colour scheme. We have used them for convenience but overridden them with Lexos styling rather unsystematically. This will obviously have to be made more systematic. Legacy class designations in the code have sometimes been left where the did not interfere with functionality. We will need to go through the code and remove them.

In `style.css` we have often left legacy styles as a reference. We will need to clean this up. Some plugins also have their own stylesheets, and it may be worth it to consolidate them with `style.css` so that there are fewer http requests on page load.

## Flyout Menus

The navbar flyout menus for clustering are submenus of a Bootstrap dropdown. This functionality is disabled in Bootstrap 3, so a plugin called SmartMenus has been used to re-enable it. There is no special markup needed for SmartMenus. Just follow the Bootstrap code for submenus in dropdowns, and add an extra submenu. The rest is automatic. That said, flyout menus should be used sparingly if at all.

## Tooltips and Popovers

In a few cases, Lexos appeared to be missing tooltips, so empty ones have been added with text calling attention to themselves.

Bootstrap has two very similar components to replace the native browser tooltip. Tooltips popup when the mouse hovers over the trigger element. Popover behaviours are more programmable, but Lexos-Bootstrap uses them in essentially the same way. The main difference is that popovers stay open until the cursor enters and then leaves the popover body. This makes them a better choice when the text contains links. However, multiple popovers in close proximity may replicate without disappearing if the user does not follow the mouseover-mouseout pattern.

Tooltips and popovers are initialised in `scripts_base.js`, so the easiest way to use them is to paste them in from one of the templates below.

#### Popover

```html
<i class="fa fa-question-circle lexos-tooltip-trigger" data-toggle="tooltip" data-html="true" data-placement="right" data-container="body" title="Some content" style=""></i>
```

#### Tooltip

```html
<i class="fa fa-question-circle lexos-popover-trigger" data-trigger="hover" data-html="true" data-toggle="popover" data-placement="right" data-container="body" data-content="Some content" style="" title=""></i>
```

`@style` may be used to adjust the size and placement of the trigger icon. The default is `margin-right:10px;font-size:14px;`. Tooltip text goes in `@title`; popover text goes in `@data-content`. In popovers, `@title` may be used to give the popover a header.

## Bootstrap Modals and Error Messages

The JQuery UI dialogs used in Lexos 2.5 have been mostly replaced with Bootstrap modals in Lexos-Bootstrap. Many examples can be seen in the right-click context menu in Manage. If possible, all error messages should be implemented in Bootstrap modals.

Two varieties of modals are loaded at the bottom of `base.html`: `error-modal` and `warning-modal`. The first has the title "Error!" and is styled with the Bootstrap "danger" class. The second has the title "Warning!" and is styled with the Bootstrap "Warning" class. The latter also has a footer with a "Cancel" button, to which other buttons are often prepended dynamically. It is typically used as an equivalent of the Javascript `confirm()` dialog. These modals are available from any tool. To change the message simply use `$(".error-modal-message").html("Your new error modal content");` or `$(".warning-modal-message").html("Your new warning modal content");`.

**Important Note:** When you add button to a modal before opening it, you are adding it to the DOM after page load. As a result, the usual jQuery method of trigger its click event--`$("#myButton").click(function(event)`--won't work. You need to use `$(document).on("click", "#myButton", function(event)`.

The "cog" icon at the top right demonstrates the use of a modal icon for another purpose such as enabling further settings or displaying _In the Margins_ content.

## Handling User Interactions with Ajax

The standard method of handling user interactions on websites is by having the user submit a form. The form values are handled by a back-end script, which then re-loads the page reflecting the user's input. The process of loading the page requires re-loading all its resources and creates an unpleasant "blip" for the user. As a result, Lexos functions are in the process of being converted to Ajax, a method of responding to user interactions without reloading the page.

Tools already converted to Ajax in Lexos:

+ Upload
+ Manage
+ Scrub
+ Cut
+ Tokenizer
+ Multicloud
+ Possibly others

Ajax works by using Javascript to react to the user's action by sending data to the server and expecting data in response from the server. Once the data has been received back, it is incorporated into the page's document object model (DOM), where it can be manipulated by Javascript. Here is a very simple example of Ajax in action. First, the front-end code:

```javascript
// When the trigger element is clicked, load the back-end response
// in the result element.
$("#trigger").click(function(){
   $("#result").load("/getResponse");
});
```

Now the Flask route:

```python
@route("/getResponse", methods=["GET", "POST"])
def get_response():
    return "success"
```

`<div id="result"></div>` will now contain the text "success".

This is a simple example which passes no data to the server. To do this, the jQuery `$.ajax()` function is used instead of `$.load()`. Before providing an example, it is important to stress that the data can be passed in a number of ways. In Lexos, it is most often convenient to send and receive data serialised and de-serialised in JSON format using the Javascript `JSON_stringify()` and `JSON_parse()` functions. These will be illustrated below. Here is a simple Ajax request using plain text data.

```javascript
$.ajax({
    method: "POST",
    url: "/getResponse",
    data: "Some user data",
    success: function(response) {
        // Add the response text to the result element
        $("#result").html(response);
    },
    error: function(jqXHR, textStatus, errorThrown){
        $("#error-modal .modal-body").html("Lexos could not perform the requested function.");
        $("#error-modal").modal();
        console.log("bad: " + textStatus + ": " + errorThrown);
    }
});
```

Some things to notice. If the Ajax request successfully receives a response from there back end, the success function is fired. If something goes wrong on the back end, the error function is triggered. For developers, the nature of the error is logged in the console, but, more importantly, a generic error message is presented to the user. This appears in a Bootstrap modal, which is already present in `base.html`. For individual Ajax requests, you should change the error message to say something more specific about the function. In examples below, the error function will be left out to save space.

The jQuery `$.ajax()` function has numerous other options which can be consulted in the [API documentation](http://api.jquery.com/jQuery.ajax/). Amongst the most useful are `beforeSend` and `complete`, which allow you to trigger functions before and after the request is sent to the server and the response has been received.

By default, data is assumed to by plain text. However, it is frequently advisable to use JSON serialisation, as in the example below.

```javascript
var data = JSON.stringify({"firstname:" "John", "lastname": "Smith"});

$.ajax({
    method: "POST",
    url: "/getResponse",
    data: "Some user data",
    contentType: 'application/json;charset=UTF-8',
    success: function(response) {
        // Add the response text to the result element
        response = JSON.parse(response);
        $("#result").html(response["firstname"]);
    }
});
```

It is important to notice here that the JSON is sent and received as a string. A JSON object on the back end must be sent back as `return json.dumps(json_object)`. Then it must be parsed on the front end with `JSON.parse()`.

In most cases, Ajax requests in Lexos will take the form above. However, there are large numbers of variations which can be used to deal with individual situations. It is best to try to replicate the format above but integrate specialised solutions where necessary.

### Handling Ajax Requests on the Back End

In the `tool_interface.py` file, Ajax requests may be handled by the Flask route's function or they may have their own functions decorated by a Flask route. Here is an illustration of the first method:

```python
@route("/myTool", methods=["GET", "POST"])
def myTool():
    # Initial Page Load
    if request.method == 'GET':
        return render_template('template.html', itm=itm,
                               numActiveDocs=num_active_docs)

    # Handle an Ajax request using the POST method
    if request.method == 'POST':
        return json.dumps({"myresponse": "success"})
```

You can also give Ajax requests their own Flask routes:

```python
@route("/getResponse", methods=["GET", "POST"])
def get_response():
    return "success"
```
This may make the code easier to follow.

## Serialising Form Data

The `base.html` template wraps most of the Lexos content in an HTML form element, making it possible to serialise all the form input values on the page in a single step. There are two ways to do this, and sometimes it is useful, if redundant, to use them both together. The first is the [HTML5 FormData API](https://developer.mozilla.org/en-US/docs/Web/API/FormData). The form values can be serialised with the following line of Javascript:

```javascript
var formData = new FormData($('form')[0]);

// Append information on the fly
formData.append("some_property", "some_value");
```

The `formData` variable can then be used as the value for the `data` option in the Ajax request. This is the preferred method for sending form data to the back end. Sometimes, however, it is useful to create a JSON object, especially if it is to be modified by the Ajax response. Here is some Javascript that accomplishes this task.

```javascript
// Function to convert the form data into a JSON object
function jsonifyForm() {
    var form = {};
    $.each($("form").serializeArray(), function (i, field) {
        form[field.name] = field.value || "";
    });
    return form;
}

// Append information on the fly
var jsonform =  jsonifyForm();
$.extend(jsonform, {"some_property": "some_value"});
```

## DataTables

[DataTables](https://datatables.net/) is loaded from CDN, and it now integrates all its plugins with a single http request. DataTables is loaded in the template files where it is needed with the following code:

```javascript
<!-- Latest compiled and minified DataTables CSS -->
<link rel="stylesheet" type="text/css" href="https://cdn.datatables.net/u/bs/jszip-2.5.0,pdfmake-0.1.18,dt-1.10.12,b-1.2.1,b-html5-1.2.1,b-print-1.2.1,fc-3.2.2,fh-3.1.2,se-1.2.0/datatables.min.css"/>

<!-- Latest compiled and minified DataTables JS --> 
<script type="text/javascript" src="https://cdn.datatables.net/u/bs/jszip-2.5.0,pdfmake-0.1.18,dt-1.10.12,b-1.2.1,b-html5-1.2.1,b-print-1.2.1,fc-3.2.2,fh-3.1.2,se-1.2.0/datatables.min.js"></script>

<script type="text/javascript" charset="utf8" src="{{ url_for('static', filename='lib/natural.js') }}?ver={{version}}"></script>
```

Currently, each plugin must be loaded individually for `LOCAL_MODE`.

The template files should then have a normal HTML table like this:

```html
<table id="example" class="table table-striped table-condensed table-hover table-bordered">
    <thead>
        <tr>
            <th>Column1</th>
            <th>Column2</th>            
        </tr>
    </thead>
    <tbody>
        <tr>
            <td>Cell 1</td>
            <td>Cell 2</td>
        </tr>
        <tr>
            <td>Cell 3</td>
            <td>Cell 4</td>
        </tr>
    </tbody>
</table>
```

To initialise the table, place the following code in the `scripts_` Javascript file:

```javscript
// Basic table initialisation
$(document).ready(function() {
    $('#example').DataTable();
});

// Initialisation with options
$(document).ready(function() {
    $('#example').DataTable({
        paging: true,
        searching: true
    });
});
```

### Notes:

* From time to time, we may need to regenerate the CDN URLs to take into account updates to DataTables. The version number for the main script and each plugin is given in the URL string. A new URL can be generated from the DataTables [download builder](https://www.datatables.net/download/index).
* The separate call to `js/natural.js` should be unnecessary in the latest versions of DataTables, but I have not figured out how to implement natural sorting. So this should be investigated and the extra script call phased out.
* In some cases, there is also a call to `https://nightly.datatables.net/fixedcolumns/js/dataTables.fixedColumns.min.js`, which fixes an overlap issue where fixed columns are used. It may not be necessary for the latest version of DataTables. This should also be investigated.

DataTables essentially transforms a normal HTML table (which must have a `thead` element) in the template file. The table is styled according to normal [Bootstrap guidelines](http://getbootstrap.com/css/#tables). A good example can be found in `manage.html`. Search for `id="demo` (probably that `id` should be changed to something more informative).

The DataTable is then initialised in the `scripts_` file, e.g. `scripts_manage.js`. In this file, the first 100 or so lines are dedicated to initialising the table with various options and handling events. Further down, there are examples of how to use Ajax requests to update the table based on values returned from the server (for instance, filtering).

DataTables has a very extensive and well-documented API with lots of options. The best way to understand them is to read the options initialised in `manage.html` and then read the [manual](https://www.datatables.net/manual/index) and [examples](https://www.datatables.net/examples/index). The [forums](https://www.datatables.net/forums/) are incredibly helpful, but be careful. Many questions refer to older versions of DataTables.

There are three current issues:

1. `lib/natural.js` should be phased out as described above.
2. In Tokenize, DataTables works well with all functions working by Ajax. The one exception is the function to rotate the table. According to the developer, "the idea of columns being vertical rather than horizontal is quite deeply baked into the current DataTables code". It may be necessary to fall back on a page reload to handle this function. So far, we are experimenting with destroying and rebuilding the table with an Ajax request.

## _In the Margins_

_In the Margins_ content is loaded by calling the Scalar API in `scripts_ITM.js`. The functions therein fetch the content from Scalar and format it for insertion in Lexos. Eventually, we will want to write functions to insert content in div elements or tooltips. Currently, ITM content can be loaded in the side panel on the left or in a Bootstrap modal. The latter is currently demonstrated by the cog icon next to the Reset button and the **Watch the Video** button in Rolling Windows.

### The Side Panel

The side panel (which is automatically closed on page load) gets its content from the following line in `base.html`:

```html
<div id="ITMPanel-itm-content" data-slug="{{ itm }}" data-type="panel" data-status="closed" style="max-height:99%;overflow-y:auto;">
```

`@data-slug` is the name of the Scalar slug to be fetched. It must be passed to the template from `lexos.py` using a variable like `@itm="best-practices"` (the current default). `@data-type="panel"` specifies the side panel as the target of the content.

### Modals

A Bootstrap modal may be targeted for ITM content by using the generic `ITM-modal` div. The cog icon demonstrates how to create button that triggers the modal:

```html
<a class="btn" id="bttn-cog" data-toggle="modal" data-target="#ITM-modal" data-slug="best-practices" data-type="dialog" href="#">
```

**Important:** If the ITM content is a YouTube video, use `data-type="video-dialog"`. Videos are not fetched directly from YouTube. The video must have a Scalar page, and `@data-slug` must contain the Scalar slug.

### Collapsible Panels

Collapsible panels for advanced options such as those in Scrub use Bootstrap's Collapse plugin. They have the following code template (here demonstrated using the stopwords option):

```html
<legend id="stopwords" class="has-chevron">Legend Text 
    <span class="fa fa-chevron-right rotate {{ 'showing' if sw_showing }}" data-target="#stopwordPanel" aria-expanded="false" aria-controls="stopwordPanel"></span>
</legend>
<div class="collapse" id="stopwordPanel">
    <div>Panel Content</div>
</div>
```

In the `base_analyze.html` template, Culling Options and Assign Temporary Labels use these collapsible panels. Some screens which leverage this template need to move Assign Temporary Lables to the top row and hide Culling Options. Code for doing this may be found at the top of `scripts_statistics.js` under the comment "Hide unnecessary divs for DTM".

## Notes on Individual Screens

### Upload

Bootstrap has native progress bars, but the tool currently uses the Lexos 2.5 progress bar.    

### Manage

Manage should be fairly complete. A previously unobserved behaviour is to select/de-select a single cell, rather than a row, on control/command-click. Selecting the cell requires a second click. The same behaviour seems to be present on the DataTables site: [https://datatables.net/extensions/select/examples/initialisation/simple.html](https://datatables.net/extensions/select/examples/initialisation/simple.html). It may be a bug in the latest version of DataTables. Again, testing is required.

### Scrub and Cut

These tools should be fully converted to Bootstrap layout and fully functional by Ajax. The placement of the action buttons is provisional&mdash;where to put them on the page is something of a design issue. 

### Tokenize

This tool has been laid out in Bootstrap and its functionality has not been fully implemented through Ajax. There are complications because of the way DataTables are initialised. This section needs some further discussion.

### Word Cloud, Multicloud, and BubbleViz

Conversion to Bootstrap was fairly straightforward for these tools, and they may only need minor aesthetic improvements to the layout. Eventually, submission of options in BubbleViz should also be switched to Ajax requests.

Note that the Multicloud toggle has been implemented using a plugin called [Bootstrap Switch](http://bootstrapswitch.com/). It is arguably less attractive than the one used in Lexos 2.5, but it is easy to integrate with Bootstrap and to re-deploy elsewhere, if needed.

### Rolling Windows

This tool has been entirely converted to Bootstrap. In the process, the options have been re-organised into a more logical flow with new labelling. A new navigational element has been introduced to jump directly to the graph when the form is submitted. Back to top arrows have been added to scroll the screen back up. Eventually, form submission should be switched to Ajax requests.

### Hierarchical Clustering

This tool has been converted to Bootstrap. The PDF dendrogram in the iframe has been replaced with an image. At the moment, this has required removing the labelling options, but we should eventually reintroduce them. In addition, scaling has been used to improve the appearance of dendrograms in the Lexos layout. Lexos can now export to Newick format so that Lexos cluster analyses can be used with other visualisation tools.

### Topword

This tool has been almost entirely re-written. It has been placed in a light Bootstrap grid layout. It may still need more tooltips and explanatory text.

## Introduction to the Back End

Lexos is built in Python 2.7 using the Flask web framework. Flask sets up a local server and handles processing tasks, including the rendering of HTML templates and the sending and receiving of http requests to and from the client. When Lexos is first run, Flask establishes a session cookie to handle information about the user's workspace. This cookie holds values that can be accessed from both the front end and the back end by means of the `session` variable. Lexos uses the `session` cookie for the following purposes:

* To cache user's options and other information.
* To send default information to the front end. Lexos defaults can be found in `constant.py`.

The `session` variable functions like a Python dictionary. Hence `session["option"]` will access the value of the specified option in the session.

The session can be renewed by calling `session_function.init()`.

When a user enters information through front-end form field, this is sent to the back end through the `request` variable. Information in the `request` variable can be accessed in a variety of ways:

* `request.method`: returns methods of the request, typically `POST` or `GET`
* `request.form`: returns a Dict containing the name each form field mapped to its value
* `request.form.getlist`: returns a Dict containing the name each form field mapped to multiple values (if there is more than one)
* `request.file`: returns a Dict containing the id of each file in an HTML file input submission
* `request.json`: returns a json object typically containing the same information as `request.form`. It is generally sent from an Ajax request

In Lexos 2, most Lexos tools required the user to submit the form, which sent the form data to `lexos.py` and then triggered a page refresh with the back-end response. In Lexos 3, some features have been transfered to Ajax functions, which send data to `lexos.py` and return a response to the front end without the need for a page refresh.


### <a name='string-manipulation'></a>String Manipulation

Play with the `join` and `split` functions before you deal with strings. Small changes in the use of these functions can make a significant difference in runtime efficiency.

## Tips for Back End Programming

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

Consider using the `filter` `map` function, the `*` operator, and in-line `for` loops when dealing with lists.

  For example use:
```python
list = map(lambda element: element[:50], list)
```
  Instead of:
```python
for i in range(len(list)):
  list[i] = list[i][:50]
```

When you initialize the list, use `*` rather than a `for` loop:

This is not used that often

For example use:
```python
empty_list = [0] * Len_list
```
Instead of:
```python
emptyMatrix = []
for _ in LenMatrix:
  emptyMatrix.append(0)
```

### `try`, `except` rather than `if`, `else`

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

## Tips for Git and GitHub

Cheng provides the following useful links on his blog:

+ [http://chantisnake.github.io](https://chantisnake.github.io/)
+ [git-installation-and-basic-configuration/](https://chantisnake.github.io/2016/06/05/git-installation-and-basic-configuration/)
+ [a-introduction-to-basic-git-concepts/](http://chantisnake.github.io/2016/06/05/a-introduction-to-basic-git-concepts/)
+ [how-to-use-git-on-pycharm-and-command-line-1/](https://chantisnake.github.io/2016/06/05/how-to-use-git-on-pycharm-and-command-line-1/)