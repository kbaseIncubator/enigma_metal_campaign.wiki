### GrowthMatrix

This uploader enables you to upload a growth data matrix in TSV (Tab-Separated Values) format.

The .tsv file is a tab-delimited text file, where each row represents a time point, while each column represents a sample (see https://github.com/kbaseIncubator/enigma_metal_campaign/wiki/GrowthMatrix-data-type for more information). Make sure the first label in the first column is "DATA" followed by tab-delimited identifiers for samples. Each row should have an identifier that always goes in the first column. Each column should have an identifier that is always in the first row. The remaining cells in the table contain population density values for the appropriate time point and sample. Make sure the first line after the Data table contains “METADATA”, “Category”, “Property”, “Unit” and “Value” labels. All experimental conditions should be described in the Metadata section. See the Data Upload and Download Guide for more information about formatting your growth data file.

### ChromatographyMatrix

This uploader enables you to upload a chromatography data matrix in TSV (Tab-Separated Values) format.

The .tsv file is a tab-delimited text file, with time points down the rows and samples across the columns (see http://kbase.us/data-upload-download-guide/chromatography-matrix/ for more information). Make sure the first label in the first column is "DATA" followed by tab-delimited identifiers for samples. Each row should have an identifier that always goes in the first column. Each column should have an identifier that is always in the first row. The remaining cells in the table contain absorbance values for the appropriate time point and sample. Make sure the first line after the Data table contains “METADATA”, “Category”, “Property”, “Unit” and “Value” labels. All experimental conditions should be described in the Metadata section. See the Data Upload and Download Guide for more information about formatting your chromatography data file.

### SamplePropertyMatrix

This uploader enables you to upload a sample properties matrix in TSV (Tab-Separated Values) format.

The .tsv file is a tab-delimited text file, with samples down the rows and property measurements across the columns (see http://kbase.us/data-upload-download-guide/sample-property-matrix/ for more information). Make sure the first label in the first column is "DATA" followed by tab-delimited labels for properties. Each row should have an identifier that always goes in the first column. Each column should have an identifier that is always in the first row. The remaining cells in the data table contain measured values for the appropriate sample and property. Make sure the first line after the Data table contains “METADATA”, “Category”, “Property”, “Unit” and “Value” labels. All experimental conditions should be described in the Metadata section. See the Data Upload and Download Guide for more information about formatting your sample properties data file.
