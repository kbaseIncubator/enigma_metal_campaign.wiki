Here are step-by-step instructions to convert your growth data file into a format supported by GrowthMatrix uploader at http://narrative-ci.kbase.us. This instructions assume you already have your growth data (absorbance or OD) in table format, with time points across the rows and sample observations across the columns. 

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img01.png|alt="source data"]]

**Important note:** all quoted words should be typed exactly as they shown.

**1.** Import your growth data into your favorite spreadsheet program (OpenOffice Calc, MS Excel, etc.).

**2.** Select all cells with absorbance values and copy the selection.

**3.** Create new document.

**4.** Paste your data, starting from the B2 cell (the second row, and the second column).

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img02.png]]

**5.** In the A1 cell (top left cell), type "DATA".

**6.** Add column identifiers.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img03a.png]]

Type "C1" in the A2 cell, "C2" in the A3 cell. Select those two cells, and drag right the bottom right corner of the selection, to the last column of your data. 

**7.** Add row identifiers.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img04a.png]]

Type "R1" in the B2 cell, "R2" in the B3 cell. Select those two cells, and drag down the bottom right corner of the selection, to the last row of your data. 

**8.** Add Metadata header.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img05.png]]

In the row below your data table, type in the first five cells: "METADATA", "Category", "Property", "Unit", "Value".

**9.** Add description.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img06.png]]

In the next row, type "T" in the first cell, "Description" in the Category column, and a brief textual description in the Value column.

**10.** Set value types.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img07.png]]

In the next row, type "T" in the first cell, "Measurement" in the Category column, "Values" in the Property column and "RawValues" in the Value column.

**11.** Add time points.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img08.png]]

Select row identifiers (all cells in the first column between "DATA" and "METADATA" cells), copy the selection, scroll down to the first empty row and paste the selection. 
At the identifier of the first row, type "TimeSeries" in the Category column, "Time" in the Property column and a unit of time in the Unit column. Acceptable units of time are "hours", "minutes", "seconds", "Hours", "Minutes", "Seconds".
Type values of time in the Value column. If your original file contains values of time, you can select them, copy and paste into the Value column.  

**12.** Add samples metadata.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img09.png]]

Each column should have at least one metadata entry about its properties. To make such entry for a sample, type its column identifier in the first cell (for example, "C1"), "Condition" in the Category column, and name of the property in the Property column (for example, name of chemical substance). For chemical substances, you can type unit of its quantity in the Unit column, and numerical value of its quantity in the Value column. Acceptable units are "pM", "nM", "uM", "mM", "M", "pg", "ng", "ug", "mg", "g". 
You can add several condition entries for each column, but they should have different names in the "Property" column. If you grew different strains, make condition entry with "Strain" in the Property column and strain name in the Value column (Unit column should be empty in such entries". 

**13.** Designate data series (optional).

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img10.png]]

If your growth data set contains replicated samples that will be grouped and averaged, you should designate them as data series. In this case, every sample (data column) in the file must have an additional metadata entry. Type a column identifier (for example, "C1") in the first column, "DataSeries" in the Category column, "SeriesID" in the Property column and a textual identifier of data series in the Value column (for example, "Series1"). Each sample may belong to one data series only.

**14.** Add additional metadata entries (optional).

You can add more entries in the metadata section to describe your data set in full details. Metadata entries describing the entire table should have "T" in the first column. Metadata entries describing a single row of data (i.e. time point) should have identifier of the row in the first column. Metadata entries describing a single column of data (i.e. sample) should have identifier of the column in the first column. Use of categories "DataSeries" and "Condition" in such entries for columns is not recommended.

**15.** Save file.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img11.png]]

Save your file as Tab-separated text. Please ensure that your file has ".txt" or ".tsv" extension .

**16.** Open narrative (https://narrative-ci.kbase.us/) in your browser.
Login with your KBase user credentials, if needed. Create new narrative or open an existing one.

**17.** Open the Data Panel.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img12a.png]]

Find the Data Panel along the left side of the screen and click the Add Data (or red “+”) button. 
This will open the Data Browser slideout. Click the Import tab (far right). 

**18.** Select the Growth data in the Data Type dropdown list, and click Next.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img13a.png]]

19. Select the Growth Data TSV file from a directory on your computer.

20. If you have no DataSeries entries in the metadata section (see #13), select either "My data have unmarked replicates, try to find them" (if your data set contains replicated samples) or "My data have no replicates". 
If you added DataSeries entries in the input file, do not change this option.

21. Enter name of the GrowthMatrix object.

22. Click the Import button. 

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img14a.png]]

Upload may take several minutes. 

23. After the import process has completed, the GrowthMatrix data object will appear in your Data Panel.

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/img15a.png]]