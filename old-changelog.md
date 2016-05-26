  * Version 1.1 fixes a JavaScript error with IE. Thanks Ulrich   --- //[[otto@valjakko.net|Otto Vainio]] 2008/03/12 04:47//
  * Version 2.0 adds possibility to use this script in all tables. Just add ''<sortable>'' before and ''</sortable>'' after your table.
  * Version 2.1 Changed one line in script.js to allow multiple sortable tables in same page
  * Version 2.2
    * Fixed usage of event registering to be more compatible with DokuWiki. Now also code plugin should work correctly.
    * A table can now be initially sorted bu setting the column number (starting from 0) in the ''<sortable>'' tag. Reverse sort by setting an ''r'' before the column number. ''<sortable 1>'' and ''<sortable r1>'' 
  * Version 2.2a Fixed some jslint error which caused CSS+JavaScript compress to break.
  * Version 2.3 adds support for [[:plugin:odt|odt]] plugin. (Thanks Aurélien Bompard) Unfortunately the sort order in page source is used. It is not possible to output the new sort order. 
  * Version 2.3a Fixed default sort with aligned text
  * version 2.4 Added options to set manual override options for column sort. (nosort, numeric, alpha, ddmm, mmdd)
  * version 2.4a css+js compress broke (again) this script. Now fixed some jslint complains.
  * version 2.5 Fixed problems with secionediting, footnotes and edittable
  * version 2.6 Added support for jQuery and dokuwiki Weatherwax ->
  * version 2.7 Fixed problem with first row not getting sorted (This may have broken something on older (pre "Ponder Stibbons") installations. So Version 2.6 is left for installatio.
  * version 2.8 Fixed problem with first row not getting sorted in default sort. Added option "sumrow" to prevent sum line sort. Also sorttype for column requires every row to match type. If not then fall back to alpha sort.
  * version 2.9 fixed problem with header row being sorted in earlier versions of dokuwiki. Also added a option for sorting back in default sort order
  * version 2.10 fixed odt export (LarsDW223)
  * version 2.11 added ip address sort. (only ipv4)
  * version 2.12 foxed php7 bug and now possible to define column>9 for default sort.
