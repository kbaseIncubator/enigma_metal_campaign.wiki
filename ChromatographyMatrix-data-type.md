The Chromatography Matrix data type contains measurements of absorbance (intensity, etc.) taken at subsequent time points. A Chromatography Matrix can be used as input for several KBase analyses including the View Chromatograms and View Chromatography Matrix  methods.

## Formatting Chromatography TSV files

Chromatography datasets can be uploaded into KBase as a tab-separated values (TSV) file using the .tsv or .txt file extension. If you are importing chromatography data from an external source or choose to populate a file with your own data, please ensure that it is formatted properly for use with KBase. For formatting of the input file, spreadsheet programs are highly recommended, but experienced users may use text editor as well. If you work in a program like MS Excel of OpenOffice Calc, save your file in Tab-delimited text format, because .xls or .ods formats are not recognized by the uploader.

Chromatography data file must contain two sections, one for absorbance values (Data section), and other for description of experimental conditions and time points (Metadata section). The Data section contains time points across the rows and sample observations across the columns. Please make sure the first label in the first column of Data section is “DATA” followed by tab-delimited identifiers for samples. All identifiers in the Chromatography TSV file are case sensitive. Sample identifiers consist of “C” with a number (C1, C2, C3 and so on) and must be unique within a file. 

Each time point measured in the chromatography dataset should have an identifier listed in the first column of the Data section. Identifiers of time points consist of “R” with a number (R1, R2, R3 and so on) and must be unique within a file. Below is an example of a properly formatted Data section of a chromatography file in TSV format:


|DATA |C1 |
|---|---|
|R1  |0.004  |
|R2  |0.006  |
|R3  |0.019  |

## Formatting the Metadata section of Chromatography TSV file

In order to successfully upload your Chromatography data into KBase, you need to describe your data as fully as possible in the Metadata section of the TSV file. The Metadata section should immediately follow the Data section. Metadata section starts with a header line containing five labels:

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|

These labels designate five columns of the Metadata section (these columns will be referred as the first column, the Category column, the Property column, the Unit column and the Value column). Each line of the Metadata section describe either the entire dataset, or a single sample (Data column), or a single time point (Data row). The leftmost column should contain either “T” or valid identifiers of columns and rows from the Data section. 

Metadata lines with “T” in the first field report properties of the whole dataset. Two required lines should be in this part of Metadata section. The first of them is a description line that should have “T” in the first field, “Description” in the second field (Category column of the metadata) and a textual description in the fifth field (Value column). The second required line contains “T” in the first column, “Measurement” in the Category column, “Values” in the Property column and “RawValues” in the Value column. You can add more lines in this section of Metadata to describe additional properties of your data table. 
Metadata lines with a data row identifier in the first field report properties of individual time points. Each data row must have one Metadata entry in the “TimeSeries” category, with “Time” or “Volume” property, proper unit and time value. The uploader recognizes the following units of time series: hours,minutes,seconds,Hours,Minutes,Seconds,mL,uL (case-sensitive). Any other Metadata entries for data rows are optional.
Metadata lines with a data column identifier in the first field report properties of individual chromatography samples. Each data column must have at least one Metadata entry in the “Measurement” category that describes the “Substance” property with name of the substance in the Value column. 
Any other Metadata entries for data columns are optional.
You can put lines in the Metadata section in any order. Below is an example of a properly formatted Metadata section of chromatography file in TSV format:

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|T |Description | | |Example|
|T |Measurement |Values | |RawValues |
|R1 |TimeSeries |Volume |mL |0 |
|R2 |TimeSeries |Volume |mL |1 |
|R3 |TimeSeries |Volume |mL |2 |
|C1 |Measurement |Substance | |Protein |

## Upload a Chromatography Matrix from a TSV formatted file

To add a Chromatography Matrix to your Narrative, find the Data Panel along the left side of the screen and click the Add Data (or red “+”) button. This will open the Data Browser slideout. Select the Import tab at the top of the slideout, select the Chromatography data in the Data Type dropdown list, and click Next. Select the TSV file for upload and click Import:
* Select the Chromatography Data TSV file from a directory on your computer
* Provide a name for the Chromatography Matrix data object
* Click the Import button

After the import process has completed, the ChromatographyMatrix data object will appear in your Data Panel

