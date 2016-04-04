Sheet
<table:table and </table:table> is sheet node

<table:table-row> and </table:table-row> <--- 1st statement gives the total number of columns (need to test this)

Then it goes table:table-row...that consists of table:table-cell (s) 

cells that are identical get a table:number-columns-repeated="xx"

Rows that are repeated get a table:number-rows-repeated="xx"

We should load a template.ods, parse the sheets into an array of table:table xml pages and arrays of values and types, we should also parse the header and footer.

the xml page will get deleted if the data gets changed, this will need recreating when the page is saved