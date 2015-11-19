---
title: Google Drive
permalink: /Google_Drive/
---

Google Spreadsheets
-------------------

### Working With Arrays

To apply a non-array function to an array, enclose the non-array function in 'ARRAYFORMULA()'.

For example, to return 'TRUE' if any cell in the array A1:C10 is blank:

=OR(ARRAYFORMULA(ISBLANK(A1:C10)))

### Function Fill-Down

Highlight the cells you wish to fill from, then use Shift-Down or Ctrl-Shift-Down to select the cells you with to fill into. Hit Ctrl-D to fill down! You can use [a similar technique and Ctrl-R](http://stackoverflow.com/questions/12621842/fill-down-google-apps-script-for-spreadsheets) to fill right.

[Category:Software](/Category:Software "wikilink")
