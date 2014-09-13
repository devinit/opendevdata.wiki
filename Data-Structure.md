## Definitions

| Term | Abbrev | Definition |
|-----|-----|-----|
|OpenDevData |ODD |The data portal that contains 'unstructured'datasets and a Joined Up Database |
|Joined Up Data Model|JUDM|A set of rules that must be conformed to in order for the joining up process to take place|
|Joined Up Database|JUDB|The repository that contains data that conforms to the joined up data model.| 
|Dataset| |A standalone table of data uploaded to _ODD_. It is defined by the metadata entered when it is uploaded. It has no structural link to _JUDB_.|
|Data-series| |A collection of values in the _JUDB_ describing a uniquely defined statistical or financial observation|
|Data record| |A single, observed numeric value stored in the _JUDB_ defined at minimum by a data-series identifier, a time_value and a space_value. ( eg. "The total population of Katakwi District in 2006 was 23000" describes a record with data-series = "Total population", time_value = "2006", space_value = "Katakwi District" and value = "23000")|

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

## _JUDM_ Rules
* Every data record MUST contain a **time_value** that MUST conform to the format specified by its **time_format**. (Valid formats are eg. year, quarter, month)
* Every data record MUST contain a **space_value** that MUST conform to a valid, coded value specified by its **space_format**. (Valid formats are eg. Region, District, County, Sub-County, Parish, Village, Installation)
* Every data record MUST contain a **data-series_identifier** that references a valid data-series that has been recorded in the _JUDB_
* Every data record MUST contain a numeric **value** which conforms to a unit of measure defined by the data series record.
* Any data record MAY contain a sector_value that MUST conform to a valid value specified by its sector_format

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