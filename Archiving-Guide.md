## Lexos Wiki Archiving Guide

For groups working on Lexos, before editing documentation, you first want to archive the current Lexos Wiki.

### Creating a new new section under Archiving

Click the edit sidebar icon, and scroll to the bottom of the code where you should see:
`<!-- Post New Sections Above -->`
<br>Copy this code:
```Markdown
<li><details close>
<summary>YYYY_MM_DD</summary>

<!-- here -->
</details></li>
```
And paste it above that line.
<br>
Where you see the `<!-- here -->` comment, paste the entire wiki up until the Archiving section.

This should create another section like this:
<ul>
<li><details close>
<summary>YYYY_MM_DD</summary>

* User's Guide
  - [[Windows Install Guide]]
  - [[macOS Install Guide]]
  - [[Linux Install Guide]]
* Developer's Guide
  - [[Lexos Bootcamp]]
  - [[Git Basic]]
  - [[Git on Pycharm]]
  - [[Python Tutorial]]
  - [[Python Coding Style Guide]]
  - [[Back End Developer's Guide]]
  - [[The Lexos 4 Frontend]]
  - [[Javascript Library Maintenance]]
  - [[In the Margins Content Guide]]
  - [[Lexos Server Deployment Guide]]
  - [[How to Install scikit-bio on Windows]]
* Proposals
  - [[Ribbon Diagram]]
  - [[Ribbon Diagrams and Document Location Mapping]]
  - [[UI Development Priorities]]
<!-- here -->
</details></li>
</ul>

NOTE: There should be a newline between `<summary>YYYY_MM_DD</summary>` and the start of the wiki code.
<br>
Also make sure to replace YYYY_MM_DD with the current date

### Editing the documentation
