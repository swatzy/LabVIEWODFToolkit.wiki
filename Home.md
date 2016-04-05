**Sheet**


    "<table:table" and "</table:table>" is sheet node

    "<table:table-row> and </table:table-row>" <--- 1st statement gives the total number of columns (need to test this)

Then it goes table:table-row...that consists of table:table-cell (s) 

cells that are identical get a table:number-columns-repeated="xx"

Rows that are repeated get a table:number-rows-repeated="xx"

We should load a template.ods, parse the sheets into an array of table:table xml pages and arrays of values and types, we should also parse the header and footer.

the xml page will get deleted if the data gets changed, this will need recreating when the page is saved.

**methods should be**

1. Create Document
2. Load Template
3. Add Sheet
4. Update Sheet
5. Get Sheet
6. Get Sheets
7. Save ODS
8. Open Document
9. Close Document

**Create Document**
Just initialise

**Load Template**
Load a template ODS from filepath, parse it into XML sheets and data

**Add Sheet**
Insert new sheet, check the name for uniqueness

**Update Sheet**
Replace all of a sheets data with new data, add sheet if it doesn't exist

