The SamplePropertyMatrix data type contains measurements of concentration of certain substances (or other chemical and physical properties) in a number of samples. A SamplePropertyMatrix can be used as input for several KBase analyses including the View Sample Properties Histogram, View Sample Properties 2D Plot, and View SamplePropertyMatrix methods.

## Formatting Sample Properties data file

Sample Properties can be uploaded into KBase from a tab-separated values (TSV) file with the .tsv or .txt file extension. If you are importing growth data from an external source or choose to populate a file with your own data, please ensure that it confirms to the KBase format described below. We recommend spreadsheet programs for formatting the input file, but text editors can be used as well.  In the MS Excel or OpenOffice Calc save your file in the Tab-delimited text format, .since xls or .ods formats are not recognized by the uploader.

Sample Properties data file always contains two sections, one for property values (Data section), and the other for a description of experimental conditions and samples (Metadata section).  

### Formatting the Data section

In the Data section, each row represents one sample, and each column depicts a property.  First label in the first column of the Data section is "DATA". Each row has an identifier in the first column, and each column has an identifier in the first row. Other cells in the Data section contain quantity values for the appropriate sample and property. 

All identifiers in the Data section are case sensitive. Property identifiers consist of “C” with a number (C1, C2, C3 and so on) and must be unique within a file.  Identifiers of samples consist of “R” with a number (R1, R2, R3 and so on) and must be unique within a file. Below is an example of a properly formatted Data section of sample properties file in TSV format:

|DATA |C1 |C2 |
|---|---|---|
|R1  |0.023  |0.019 |
|R2  |0.173  |0.003 |
|R3  |0.022  |0.002 |

### Formatting the Metadata section

The Metadata section immediately follows the Data section and needs to be complete.  If some required data (see below) are missing, upload will fail.   The Metadata section starts with a header line that contains the following column labels:  “METADATA”, “Category”, “Property”, “Unit” and “Value”. 

These five columns will be referred as the first column, the Category column, the Property column, the Unit column and the Value column. Rows of the Metadata section can be related to the entire dataset, or a single sample, or a single property.  Each row has a label in the first field indicating different types of metadata.

All metadata rows with a label “T” in the first field contain properties of the whole dataset. There could be many lines describing the whole dataset, but two of them are mandatory. The first of them is a description line that has “T” in the first column, the word “Description” in the Category column and a textual description in the Value column.  The second required row contains “T” in the first column, the word “Measurement” in the Category column, the word “Values” in the Property column and the word “RawValues” in the Value column. One can add more lines in this section of Metadata to describe additional properties of the entire dataset. All additional rows should contain “T” in the first column. For example, rows describing experiment details should have a word “Experiment” in the Category column, and may have any text in the Property, Unit and Value columns.

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|T|Description|||Put description here|
|T|Measurement|Values||RawValues|
|T|Experiment|Optional category for experiment details|||

Metadata lines with a data row identifier from the Data section in the first field contain properties of individual samples. Each data row must have a metadata entry with a word “Sample” in the Category column, “Name” in the Property column, and unique name of sample (in text format) in the Value column. Any other Metadata entries for data rows are optional. For example, additional metadata lines in the “Sample” Category may describe sample characteristics, while metadata lines with a word “Experiment” in the “Category” column may describe details of experiment for the sample.

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|R1|Sample|Name||Put sample name here|
|R1|Experiment|Optional category for experiment details (temperature, etc.)|||

Metadata lines of an individual property contain the identifier of the respective column from the Data section in the first Metadata column. Each data column should have at least one Metadata entry with a word “Property” in the Category column, a word “Name” in the Property column, and a name of property (for example, chemical substance) in the Value column. Other required metadata entry for a Data column should have a word “Property” in the Category column, a word “Measurement” in the Property column (for example, name of chemical substance), name of a concentration/weight unit in the Unit column (pM,nM,uM,mM,M,pg,ng,ug,mg,g), and a name of the measured characteristic (for example, concentration or weight) in the Value column. 

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
C1	Property	Name		Put name here
C1	Property	Measurement	(M/mM/uM...)	Concentration etc.
C1	DataSeries	SeriesID		Put name here
C1	Experiment	Optional category for experiment details (media, etc.)

If the sample properties data contain replicated measurements, user may mark them as a data series in the Metadata section. For each property, add a metadata line with data column identifier in the first column, a word “DataSeries” in the Category column, a word “SeriesID” in the Property column and a textual identifier in the Value column. All replicated properties within data series have the same series identifier. You can also let the SamplePropertyMatrix uploader to identify series of replicated measurements by finding properties with identical names if user selects such option in the uploader (see below).

Any other Metadata entries for data columns are optional.

You can put lines in the Metadata section in any order. Below is an example of a properly formatted Metadata section of a sample properties file in TSV format:

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|T |Description | | |Example|
|T |Measurement |Values | |RawValues |
|R1 |Sample |Name | |Sample 0 |
|R2 |Sample |Name | |Sample 1 |
|R3 |Sample |Name | |Sample 2 |
|C1 |DataSeries |SeriesID | |Molybdenum |
|C1 |Property |Name | |Mo1 |
|C1 |Property |Measurement |uM |Concentration |
|C2 |DataSeries |SeriesID | |Molybdenum |
|C2 |Property |Name | |Mo2 |
|C3 |Property |Measurement |uM |Concentration |

## Examples of complete Sample Properties data files:

https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/test/samples-data/samples-data3.txt

## Upload a SamplePropertyMatrix from a tab-separated values (TSV) formatted file

To add a SamplePropertyMatrix to your Narrative, find the Data Panel along the left side of the screen and click the Add Data (or red “+”) button. This will open the Data Browser slideout. Select the Import tab at the top of the slideout, select the Sample Properties data in the Data Type dropdown list, and click Next. Select the TSV file for upload and click Import:

* Select the Sample properties data TSV file from a directory on your computer

* Select the appropriate option if your sample properties data has series of replicates. If replicated property measurements are properly marked in the Metadata section of the TSV file (see above), select the first option (“My data have replicates, marked in metadata section”). If your data have replicated measurements, but no series are described in the Metadata section, select the second option (“My data have unmarked replicates, try to find them”). If your data have no replicated samples, select the third option (“My data have no replicates”).

* Provide a name for the SamplePropertyMatrix data object

* Click the Import button

After the import process has completed, the SamplePropertyMatrix data object will appear in your Data Panel.





The Sample Property Matrix data type contains measurements of concentration of certain substances (or other chemical and physical properties) in a number of samples. A Sample Property Matrix can be used as input for several KBase analyses including the View Sample Properties Histogram, View Sample Properties 2D Plot, and View SamplePropertyMatrix  methods.

## Formatting Sample Properties TSV files

Sample Properties datasets can be uploaded into KBase as a tab-separated values (TSV) file using the .tsv or .txt file extension. If you are importing sample properties data from an external source or choose to populate a file with your own data, please ensure that it is formatted properly for use with KBase. For formatting of the input file, spreadsheet programs are highly recommended, but experienced users may use text editor as well. If you work in a program like MS Excel of OpenOffice Calc, save your file in Tab-delimited text format, because .xls or .ods formats are not recognized by the uploader. 

Sample properties data file must contain two sections, one for property values (Data section), and other for description of experimental conditions and samples (Metadata section). The Data section contains samples across the rows and property measurements across the columns. Please make sure the first label in the first column of Data section is “DATA” followed by tab-delimited identifiers for properties. All identifiers in the Sample properties TSV file are case sensitive. Sample identifiers consist of “C” with a number (C1, C2, C3 and so on) and must be unique within a file. 

Each sample measured in the dataset should have an identifier listed in the first column of the Data section. Identifiers of samples consist of “R” with a number (R1, R2, R3 and so on) and must be unique within a file. Below is an example of a properly formatted Data section of sample properties file in TSV format:

|DATA |C1 |C2 |
|---|---|---|
|R1  |0.023  |0.019 |
|R2  |0.173  |0.003 |
|R3  |0.022  |0.002 |

## Formatting the Metadata section of Sample Properties TSV file

In order to successfully upload your Sample Properties data into KBase, you need to describe your data as fully as possible in the Metadata section of the TSV file. The Metadata section should immediately follow the Data section. Metadata section starts with a header line containing five labels:

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|

These labels designate five columns of the Metadata section (these columns will be referred as the first column, the Category column, the Property column, the Unit column and the Value column). Each line of the Metadata section describe either the entire dataset, or a single sample (Data column), or a single time point (Data row). The leftmost column should contain either “T” or valid identifiers of columns and rows from the Data section. 

Metadata lines with “T” in the first field report properties of the whole dataset. Two required lines should be in this part of Metadata section. The first of them is a description line that should have “T” in the first field, “Description” in the second field (Category column of the metadata) and a textual description in the fifth field (Value column). The second required line contains “T” in the first column, “Measurement” in the Category column, “Values” in the Property column and “RawValues” in the Value column. You can add more lines in this section of Metadata to describe additional properties of your data table. 

Metadata lines with a data row identifier in the first field report properties of individual time points. Each data row must have one Metadata entry with “Sample” in the Category column, “Name” in the Property column and a name of sample in the Value column (this name will be used for data visualization). Any other Metadata entries for samples (data rows) are optional.

Metadata lines with a data column identifier in the first field report properties of individual sample properties. Each data column should have two required metadata entries. One of these entries should have “Property” in the Category column, “Name” in the Property column and a name of sample property in the Value column (this name will be used for data visualization). The second required entry should have “Property” in the Category column, “Measurement” in the Property column, unit of measurement in the Unit column, and a name of measured characteristic (for example, “Concentration”) of the property in the Value column. Each data column can have only one “Property.Measurement” entry.

This entry must have at least one Metadata entry in the “Condition” category. Such entries should have a name of condition in the property column, unit name in the Unit column, and numerical value in the Value column. The uploader recognizes the following units for conditions: pM,nM,uM,mM,M,pg,ng,ug,mg,g (case-sensitive). 
If the data contain replicated measurements, user may designate them as a group of columns in the Metadata section. For each data column identifier, add a line with “DataSeries” in the Category column, “SeriesID” in the Property column and name of series (textual) in the Value column. Replicated samples must have the identical series names. In addition, the Sample Property Matrix uploader can try to identify replicated measurements by finding “Property.Measurement” entries with identical values, if user selects such option in the uploader (see below).
Any other Metadata entries for data columns are optional.

You can put lines in the Metadata section in any order. Below is an example of a properly formatted Metadata section of sample properties file in TSV format:


|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|T |Description | | |Example|
|T |Measurement |Values | |RawValues |
|R1 |Sample |Name | |Sample 0 |
|R2 |Sample |Name | |Sample 1 |
|R3 |Sample |Name | |Sample 2 |
|C1 |DataSeries |SeriesID | |Molybdenum |
|C1 |Property |Name | |Mo1 |
|C1 |Property |Measurement |uM |Concentration |
|C2 |DataSeries |SeriesID | |Molybdenum |
|C2 |Property |Name | |Mo2 |
|C3 |Property |Measurement |uM |Concentration |

## Upload a Sample Property Matrix from a TSV formatted file]

To add a SamplePropertyMatrix object to your Narrative, find the Data Panel along the left side of the screen and click the Add Data (or red “+”) button. This will open the Data Browser slideout. Select the Import tab at the top of the slideout, select the Sample properties data in the Data Type dropdown list, and click Next. Select the TSV file for upload and click Import:
* Select the Sample Properties Data TSV file from a directory on your computer
* Select the appropriate option if your sample properties data has replicated measurements. If replicated samples are properly marked in the Metadata section of the TSV file (see above), select the first option (“My data have replicates, marked in metadata section”). If your data have replicated samples, but no series are described in the Metadata section, select the second option (“My data have unmarked replicates, try to find them”). If your data have no replicated samples, select the third option (“My data have no replicates”).
* Provide a name for the Sample Property Matrix data object
* Click the Import button

After the import process has completed, the SamplePropertyMatrix data object will appear in your Data Panel

