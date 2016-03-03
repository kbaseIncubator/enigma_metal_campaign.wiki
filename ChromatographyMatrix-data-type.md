The ChromatographyMatrix data type contains measurements of absorbance (intensity, etc.) taken at subsequent time points. A Chromatography Matrix can be used as input for several KBase analyses including the View Chromatograms and View Chromatography Matrix methods.

## Formatting Chromatography data file

Chromatography datasets can be uploaded into KBase from a tab-separated values (TSV) file with the .tsv or .txt file extension. If you are importing chromatography data from an external source or choose to populate a file with your own data, please ensure that it confirms to the KBase format described below. We recommend spreadsheet programs for formatting the input file, but text editors can be used as well.  In the MS Excel or OpenOffice Calc save your file in the Tab-delimited text format, .since xls or .ods formats are not recognized by the uploader.

Chromatography data file always contains two sections, one for the absorbance values (Data section), and the other for a description of experimental conditions and time points (Metadata section).  

### Formatting the Data section

In the Data section, each row represents one time point, and each column depicts a sample.  First label in the first column of the Data section is "DATA". Each row has an identifier in the first column, and each column has an identifier in the first row. Other cells in the Data section contain absorbance values for the appropriate time point and sample. 

All identifiers in the Data section are case sensitive. Sample identifiers consist of “C” with a number (C1, C2, C3 and so on) and must be unique within a file.  Identifiers of time points consist of “R” with a number (R1, R2, R3 and so on) and must be unique within a file. Below is an example of a properly formatted Data section of chromatography file in TSV format:

|DATA |C1 |
|---|---|
|R1  |0.004  |
|R2  |0.006  |
|R3  |0.019  |

### Formatting the Metadata section

The Metadata section immediately follows the Data section and needs to be complete.  If some required data (see below) are missing, upload will fail. The Metadata section starts with a header line that contains the following column labels:  “METADATA”, “Category”, “Property”, “Unit” and “Value”. 

These five columns will be referred as the first column, the Category column, the Property column, the Unit column and the Value column. Rows of the Metadata section can be related to the entire dataset, or a single sample, or a single time point.  Each row has a label in the first field indicating different types of metadata.

All metadata rows with a label “T” in the first field contain properties of the whole dataset. There could be many lines describing the whole dataset, but two of them are mandatory. The first of them is a description line that has “T” in the first column, the word “Description” in the Category column and a textual description in the Value column.  The second required row contains “T” in the first column, the word “Measurement” in the Category column, the word “Values” in the Property column and the word “RawValues” in the Value column. One can add more lines in this section of Metadata to describe additional properties of the entire dataset. All additional rows should contain “T” in the first column. For example, rows describing experiment details should have a word “Experiment” in the Category column, and may have any text in the Property, Unit and Value columns.

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|**T**|**Description**|||_Put description here_|
|**T**|**Measurement**|**Values**| |**RawValues**|
|**T**|**Experiment**|_Optional category for experiment details_|||

Metadata lines with a data row identifier from the Data section in the first field contain properties of individual time points. Each data row must have a metadata entry with a word “TimeSeries” in the Category column, a word “Time” or “Volume” in the Property column, a proper unit (hours,minutes,seconds,Hours,Minutes,Seconds,ml,ul) in the Unit column and the time value (in decimal format) in the Value column. Any other Metadata entries for data rows are optional.

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|**R1**|**TimeSeries**|**Time** _or_ **Volume**|_(h/m/s...)_|_Numerical value here_|
|**R1**|**Experiment**|_Optional category for experiment details (temperature, etc.)_|||

Metadata lines of an individual sample contain the identifier of the respective column from the Data section in the first Metadata column. Each data column must have at least one Metadata entry with a word “Measurement” in the Category column, a word “Substance” in the Property column (for example, name of chemical substance), and name of the substance measured (for example, “Protein”) in the Value column. 

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|**C1**|**Measurement**|**Substance**||_Put name here_|
|**C1**|**Experiment**|_Optional category for experiment details (media, etc.)_|||

Any other Metadata entries for data columns are optional.

You can put lines in the Metadata section in any order. Below is an example of a properly formatted Metadata section of a chromatography file in TSV format:

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|T |Description | | |Example|
|T |Measurement |Values | |RawValues |
|R1 |TimeSeries |Volume |ml |0 |
|R2 |TimeSeries |Volume |ml |1 |
|R3 |TimeSeries |Volume |ml |2 |
|C1 |Measurement |Substance | |Protein |

Examples of a Chromatography data files:


* Chromatography data example with one sample:

https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/example-data/chromatography-protein-example.txt

* Chromatography data example with eight samples:

https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/example-data/chromatography-metals-example.txt

* Chromatography data example with eight samples and additional metadata lines:

https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/example-data/chromatography-metals-example-moremeta.txt

## Upload a Chromatography Matrix from a tab-separated values (TSV) formatted file

To add a ChromatographyMatrix to your Narrative, find the Data Panel along the left side of the screen and click the Add Data (or red “+”) button. This will open the Data Browser slideout. Select the Import tab at the top of the slideout, select the Chromatography data in the Data Type dropdown list, and click Next. Select the TSV file for upload and click Import:

* Select the Chromatography data TSV file from a directory on your computer

* Provide a name for the Chromatography Matrix data object

* Click the Import button

After the import process has completed, the ChromatographyMatrix data object will appear in your Data Panel.

