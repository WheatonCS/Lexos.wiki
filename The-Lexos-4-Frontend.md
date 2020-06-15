## The Lexos 4 Frontend

The following guide will familiarize you with the codebase of the Lexos 4 frontend and the development practices that should be followed when working with it.


## Index

- [General](#general)
- [File Structure](#file-structure)
- [HTML](#html)
- [CSS](#css)
- [JavaScript](#javascript)
- [Conclusion](#conclusion)


## General

To keep the codebase consistent, there are a few general rules to follow. Use `snake_case` for JS and `kebab-case` for HTML and CSS. Prefer to use verbose names rather than terse ones; prefer to not abbreviate words. Similarly, write in complete sentences for JS comments and documentation. Use ESLint configured with the `.eslintrc.json` file so that your JS code conforms to standard syntax and documentation conventions.


## File Structure

The frontend code is located in `lexos/frontend`. This contains three important subfolders: `html`, `css`, and `js`. Within each of these folders is a file for each webpage and a `helpers` subfolder which contains any code that is shared between multiple pages or otherwise benefits from being separated from the page-specific files.

The separation between HTML, CSS, and JS is necessary to keep the codebase organized and maintainable. If someone wants to change CSS or JS, they will expect to look in the `css` or `js` folder. Do not embed JS or CSS in the HTML files and only include HTML and CSS in JS files when it is necessary for dynamic content.

Each page has its own HTML, CSS, and JS file which should contain only code specific to that page. No code should be duplicated in multiple files. Instead, put the duplicate code in an appropriately named file in the `helpers` folder and include that file in each page that needs it.


## HTML

HTML files define the elements that are initially loaded on a page.

Lexos uses Jinja in its HTML files. The main purpose for using Jinja is to allow HTML to be reused, reducing code duplication. As mentioned previously, HTML that is used by multiple files is in the `helpers` folder. These are then included in the files that need it using Jinja. Currently, there are three helpers or "templates":

`base-template.html` is the base of all other pages and templates. It provides the elements which are common to all pages such as the navbar, the footer, and essential JS and CSS includes.

`visualize-template.html` is the base of many visualize pages (Word Cloud, Multicloud, Bubbleviz). It inherits from the base template. Additionally it includes D3 and JS and CSS common to visualize pages as well as a graph section with options for font, term count, color, and PNG, SVG, and fullscreen buttons.

`analyze-template.html` is similarly the base of many analyze pages (Dendrogram, K-Means, Consensus Tree, Similarity Query, and Top Words). It inherits from the base template. Additionally it includes Plotly and JS and CSS common to analyze pages as well as an analysis options section with sections for tokenizing, normalizing, and culling.

 Another use for Jinja is that it facilitates passing variables from the backend to HTML directly. One example of this is the active document count which appears at the bottom of the page. For the specifics on these features, consult the [Jinja documentation](https://jinja.palletsprojects.com/).


## CSS

CSS files are for modifying the layout and appearance of elements on the page.

Lexos heavily uses CSS [grid](https://www.w3schools.com/css/css_grid.asp) and [flexbox](https://www.w3schools.com/css/css3_flexbox.asp) for layout. Grid and flexbox make creating dynamic layouts easy. Use grid for two-dimensional layouts and flexbox for one-dimensional layouts. These should be your go-to for centering items, creating the structure of a page, creating tables or lists, and for layout in general.

Use CSS [variables](https://www.w3schools.com/css/css3_variables.asp) for values that are going to be used multiple times. Define the variables in the [root element](https://developer.mozilla.org/en-US/docs/Web/CSS/:root). CSS variables make it easy to change values. With them, rather than going through every CSS file that contained the value and changing it, the value only needs to be changed in the variable definition.

Familiarize yourself with grid, flexbox, and variables before working on Lexos' CSS.

Modify a HTML tag's style directly when you want a style to apply to all elements of that type. Use classes for styles that you want to apply to multiple elements. Use IDs for unique styles that only appear once per page. Make sure your class and ID names are similar to the ones that exist in the codebase.

The CSS files in the `helpers` folder are either shared between multiple files or otherwise benefit from being separated out from page CSS. There are some files of special note here. `common.css` defines styles for tags and common elements such as buttons and tooltips, `classes.css` defines general-purpose classes, `fonts.css` defines the fonts, and `variables.css` defines general-purpose variables. All three of these are included in `base-template.html`, making them available throughout the website. The rest of the CSS files should be self-explanitory in their name. Note that some CSS helper files are for dynamic content created with JS rather than content in the HTML files.


## JavaScript

JS files define the interactivity of a webpage and its elements.

Lexos heavily uses [jQuery Core](https://learn.jquery.com/using-jquery-core/). Essentially, jQuery is a shorthand/syntax sugar library for JS. Generally jQuery results in more readable and maintainable code, so use of jQuery should be preferred over the equivalent plain JS except in situations where you are certain it introduces a perceivable performance bottleneck.

Familiarize yourself with the basics of jQuery Core before working on Lexos JS.

Like the HTML and CSS helpers, it is also a good idea to become familiar with the files in the JS `helpers` folder so that you understand how the website works and so can use them in your own JS code where appropriate. If there is already a JS file that does what you need or is close to what you need, you should use the functionality in that file or try to expand it to fit your needs rather then rewriting something similar. Below is a brief overview of the JS helper files:

### Helpers related to HTML templates
- `base.js` - The JS related to `base-template.html`. Contains the functionality for the navbar and footer.

- `popup.js` - Used in `base-template.html`. Contains the functionality for creating a popup. This is used by many elements on the site.

- `utility.js` - Used in `base-template.html`. Contains various general-purpose utility function such as getting the mouse position, getting the size of elements, and sending AJAX requests.

- `visualize-template.js` - The JS related to `visualize-template.html`. Contains the functionality for the visualize settings, including color changing and SVG and PNG download generation.

- `analyze-template.js` - The JS related to `analyze-template.html`. Contains the functionality for the analyze settings, including its tooltips and input validation.

### Helpers for functionality that is used on multiple pages

- `document-previews.js` - Used in `cut.html` and `scrub.html`. Contains the functionality for previewing changes made to the active documents.

- `graph.js` - Used in `dendrogram.html`, `k-means.html`, `rolling-window.html`, and `statistics.html`. Contains the functionality for creating Plotly graphs, saving them, and displaying them in fullscreen.

- `table.js` - Used in `content-analysis.html`, `manage.html`, `similarity-query.html`, `statistics.html`, `tokenize.html`, and `top-words.html`. Defines a table class that is used on many pages. It has sorting, pagination, download, and searching capabilities.

- `tree-options.js` - Used in `consensus-tree.html` and `dendrogram.html`. Contains functionality for creating a tree options popup that allows a user to select from a variety of distance and linkage methods.

### Helpers for separated out functionality used on a single page:

- `manage-table.js` - Used in `manage.html`. Contains the functionality for creating and soting the manage table and select/deselect all.

- `manage-table-selection-box.js` - Used in `manage.html`. Contains the functionality for the manage table's selection box.

- `point.js` - Used in `manage.html`. Contains a class representing a 2D point. Used for the manage table selection box.

- `message.js` - Used in `upload.html`. Contains functionality for displaying a temporary popup message.


## Conclusion
Now you know the basics of the existing frontend codebase and the guidelines that should be followed when adding to it. Happy contributing!