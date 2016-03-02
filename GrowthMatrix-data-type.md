The Growth Matrix data type contains measurements of population density (typically, absorbance of microbial culture) taken at subsequent time points. A Growth Matrix can be used as input for several KBase analyses including the Fit Growth Curve, View Growth Curves, and View Growth Matrix methods.

## Formatting Growth data file

Growth datasets can be uploaded into KBase from a tab-separated values (TSV) file with the .tsv or .txt file extension. If you are importing growth data from an external source or choose to populate a file with your own data, please ensure that it confirms to the KBase format described below. We recommend spreadsheet programs for formatting the input file, but text editors can be used as well.  In the MS Excel or OpenOffice Calc save your file in the Tab-delimited text format, .since xls or .ods formats are not recognized by the uploader.
Growth data file always contains two sections, one for the absorbance or other population density values (Data section), and the other for a description of experimental conditions and time points (Metadata section).  

### Formatting the Data section

In the Data section, each row represents one time point, and each column depicts a sample.  First label in the first column of the Data section is "DATA". Each row has an identifier in the first column, and each column has an identifier in the first row. Other cells in the Data section contain population density values for the appropriate time point and sample. 

All identifiers in the Data section are case sensitive. Sample identifiers consist of “C” with a number (C1, C2, C3 and so on) and must be unique within a file.  Identifiers of time points consist of “R” with a number (R1, R2, R3 and so on) and must be unique within a file. Below is an example of a properly formatted Data section of growth file in TSV format:

|DATA |C1 |C2 |
|---|---|---|
|R1  |0.11  |0.11 |
|R2  |0.18  |0.17 |
|R3  |0.46  |0.40 |

### Formatting the Metadata section

The Metadata section immediately follows the Data section and needs to be complete.  If some required data (see below) are missing, upload will fail.   The Metadata section starts with a header line that contains the following column labels:  “METADATA”, “Category”, “Property”, “Unit” and “Value”. 

These five columns will be referred as the first column, the Category column, the Property column, the Unit column and the Value column. Rows of the Metadata section can be related to the entire dataset, or a single sample, or a single time point.  Each row has a label in the first field indicating different types of metadata.

All metadata rows with a label “T” in the first field contain properties of the whole dataset. There could be many lines describing the whole dataset, but two of them are mandatory. The first of them is a description line that has “T” in the first column, the word “Description” in the Category column and a textual description in the Value column.  The second required row contains “T” in the first column, the word “Measurement” in the Category column,  the word “Values” in the Property column and the word “RawValues” in the Value column. One can add more lines in this section of Metadata to describe additional properties of the entire dataset. All additional rows should contain “T” in the first column. For example, rows describing experiment details should have a word “Experiment” in the Category column, and may have any text in the Property, Unit and Value columns.

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|**T**|**Description**|||_Put description here_|
|**T**|**Measurement**|**Values**| |**RawValues**|
|**T**|**Experiment**|_Optional category for experiment details_ |

Metadata lines with a data row identifier from the Data section in the first field contain properties of individual time points. Each data row must have a metadata entry with a word “TimeSeries” in the Category column, “Time” in the Property column, a proper time unit (hours,minutes,seconds,Hours,Minutes,Seconds) in the Unit column and the time value (in decimal format) in the Value column. Any other Metadata entries for data rows are optional.

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|**R1**|**TimeSeries**|**Time**|_(h/m/s...)_|_Numerical value here_|
|**R1**|**Experiment**|_Optional category for experiment details (temperature, etc.)_|

Metadata lines of an individual sample contain the identifier of the respective column from the Data section in the first Metadata column. Each data column must have at least one Metadata entry with a word “Condition” in the Category column, name of condition in the Property column (for example, name of chemical substance), name of a concentration/weight unit in the Unit column (pM,nM,uM,mM,M,pg,ng,ug,mg,g or nothing), and numerical value of weght/concentration in the Value column. 

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|**C1**|**Condition**|_Put name here_|_(M/mM/uM...)_|_Numerical value here_|
|**C1**|**DataSeries**|**SeriesID**||_Put name here_|
|**C1**|**Experiment**|_Optional category for experiment details (media, etc.)_|

If the growth data contain replicated samples, user may mark them as a data series in the Metadata section. For each sample, add a metadata line with data column identifier in the first column, a word “DataSeries” in the Category column, a word “SeriesID” in the Property column and a textual identifier in the Value column. All replicated samples within data series have the same series identifier. You can also let the Growth Matrix uploader to identify series of replicated samples by grouping together samples with identical set of conditions  if user selects such option in the uploader (see below).

Any other Metadata entries for data columns are optional.

You can put lines in the Metadata section in any order. Below is an example of a properly formatted Metadata section of a growth file in TSV format:

|METADATA |Category |Property |Unit |Value |
|---|---|---|---|---|
|T |Description | | |Example|
|T |Measurement |Values | |RawValues |
|R1 |TimeSeries |Time |hours |0 |
|R2 |TimeSeries |Time |hours |1 |
|R3 |TimeSeries |Time |hours |2 |
|C1 |DataSeries |SeriesID | |S1 |
|C1 |Condition |Glucose |mM |10 |
|C2 |DataSeries |SeriesID | |S2 |
|C2 |Condition |Lactose |mM |10 |

### Examples of complete Growth data files:

[[https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/img/growth-data-file.png]]

* Growth data example with five samples and one varying condition between samples:

<https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/example-data/growth-data-example.txt>

* Growth data example with ten samples in five data series and one varying condition between samples:

<https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/example-data/growth-data8-series-example.txt>

* Growth data example with ten samples in five data series and two varying conditions between samples:

<https://github.com/kbaseIncubator/enigma_metal_campaign/blob/master/example-data/growth-data8-strains-series-example.txt>

## Upload a Growth Matrix from a tab-separated values (TSV) formatted file

To add a GrowthMatrix to your Narrative, find the Data Panel along the left side of the screen and click the Add Data (or red “+”) button. This will open the Data Browser slideout. Select the Import tab at the top of the slideout, select the Growth data in the Data Type dropdown list, and click Next. Select the TSV file for upload and click Import:
* Select the Growth Data TSV file from a directory on your computer
* Select the appropriate option if your growth data has series of replicates. If replicated samples are properly marked in the Metadata section of the TSV file (see above), select the first option (“My data have replicates, marked in metadata section”). If your data have replicated samples, but no series are described in the Metadata section, select the second option (“My data have unmarked replicates, try to find them”). If your data have no replicated samples, select the third option (“My data have no replicates”).
* Provide a name for the Growth Matrix data object
* Click the Import button
After the import process has completed, the GrowthMatrix data object will appear in your Data Panel

