## Tables

|Table Name|Description|
|---|---|
|Data|The database that conforms to _JUDM_ rules|
|Data-Series|Metadata describing the 'topics' stored in the Data Table|
|Datasets|Metadata describing all datasets (whether _JUDM_ compatible or not) uploaded to _ODD_|


## Data fields

|Field|Format|Definition|
|---|---|---|
|dataset_identifier| |A key to a record in the Datasets table that explains the provenance of this data|
|data-series_identifier|  | A key to a record in the Data-Series table that explains the topic that this record is an observation of|
|time_value|  |The year, quarter, or month of this observation|
|time_format|  |A code from a fixed list indicating the format of the time value|
|space_value|  |The geographic scope of this observation. A code identifying a region, district, county, etc|
|space_format|  |A code from a fixed list indicating the geographic definition of the space value|
|value|  |The value of the observation|

## Data-Series Fields

|Field|Format|Definition|
|---|---|---|
|data-series_identifier
|title
|unit_of_measure
|sector|
|data_source
|notes
|...etc

## Datasets Fields

|Field|Format|Definition|
|---|---|---|


## Adding data to the _JUDB_
* Data is added manually to the JUDB through importing all or part of dataset by means of an import wizard which will:
  * Identify a column in the dataset that contains a time_value
     * Specify the time_format of the column
     * Validate that all values conform to the time_format
  * Identify a column in the dataset that contains a space_value
    * Specify the space_format of the column
    * If necessary convert values from text into codes
    * Validate that all values conform to valid codes for the specified space_format
  * Identify one or more columns in the dataset that contain values for a usable data-series and for each column
    * Either associate the column with an existing data-series
    * Or create a new data-series record with all necessary metadata
    * Validate that all values in column conform to unit of measure requirements
  * If required, identify a column in the dataset that contains a sector_value 
    * Specify the sector_format of the column
    * Validate that all values conform to the sector_format