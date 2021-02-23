This wiki page is a guide for using Ajax and jQuery to pass information from frontend to the backend.

<!-- TOC -->

- [Introduction to jQuery](#introduction-to-jquery)
- [Introduction to Ajax](#introduction-to-ajax)
- [Ajax and jQuery with Flask](#ajax-and-jquery-with-flask)
- [Replacing jQuery with native JavaScript6](#replacing-jquery-with-native-javascript6)

<!-- /TOC -->

## Introduction to jQuery
jQuery is a relatively lightweight JavaScript library that allows for a simplified way to interact with the [Document Object Model](https://www.w3schools.com/js/js_htmldom.asp) or DOM for short. jQuery allows for a much simpler way to refer to the document when attempting to get data from an HTML page. jQuery functions require three basic parts, the $ flag to access the document, the name of a selector in quotes inside parentheses after the $, and the action taken on the selector. A comprehensive list of valid selectors can be found [here](https://api.jquery.com/category/selectors/). The basic setup looks like this
 
`$(#selector).hide()`

If the selector section is left blank, jQuery will use default to the document as a whole. For example, 

`$.ready()`

will perform an action when the document itself is readied. 