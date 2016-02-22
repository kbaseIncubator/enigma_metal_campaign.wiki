Here are step-by-step instructions to convert your growth data file into a format supported by GrowthMatrix uploader at http://narrative-ci.kbase.us. This instructions assume you already have your growth data (absorbance or OD) in table format, with time points across the rows and sample observations across the columns. 

**Important note:** all quoted words should be typed exactly as they shown.

1. Import your growth data into your favorite spreadsheet program (OpenOffice Calc, MS Excel, etc.).

2. Select all cells with absorbance values and copy the selection.

3. Create new document.

4. Paste your data, starting from the B2 cell (the second row, and the second column).

5. In the A1 cell (top left cell), type "DATA".

6. Add column identifiers.
Type "C1" in the A2 cell, "C2" in the A3 cell. Select those two cells, and drag right the bottom right corner of the selection, to the last column of your data. 

7. Add row identifiers.
Type "R1" in the B2 cell, "R2" in the B3 cell. Select those two cells, and drag down the bottom right corner of the selection, to the last row of your data. 

8. Add Metadata header.
In the row below your data table, type in the first five cells: "METADATA", "Category", "Property", "Unit", "Value".

9. Add description.
In the next row, type "T" in the first cell, "Description" in the Category column, and a brief textual description in the Value column.

10. Set value types.
In the next row, type "T" in the first cell, "Measurement" in the Category column, "Values" in the Property column and "RawValues" in the Value column.

11. Add time points.
Select row identifiers (all cells in the first column between "DATA" and "METADATA" cells), copy the selection, scroll down to the first empty row and paste the selection. 
At the identifier of the first row, type "TimeSeries" in the Category column, "Time" in the Property column and a unit of time in the Unit column. Acceptable units of time are: "hours", "minutes", "seconds", "Hours", "Minutes", "Seconds".
Type values of time in the Value column. If your original file contains values of time, you can select them, copy and paste into the Value column.  

12. Add 

9. Add column metadata
10. Save file
11. Open narrative
12. Open import tab
13. Set parameters
14. Upload data