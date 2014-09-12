## Definitions

* **OpenDevData** (_ODD_) is our data portal that contains datasets and a Joined Up Database
* The **Joined Up Data Model** _JUDM_ is a set of rules that must be conformed to in order for the joining up process to take place.
* **Joined Up Database** (_JUDB_) refers to the repository that contains data the conforms to our joined up data model. 
* A **dataset** is a standalone table of data uploaded to _ODD_. It is defined by the metadata entered when it is uploaded. It has no structural link to _JUDB_.
* A **data-series** in the _JUDB_ is a collection of values describing a uniquely defined statistical or financial observation.
* A **data record** in the _JUDB_ contains a single, observed numeric value defined at minimum by a data-series, a time_value and a space_value. ( eg. "The total population of Katakwi District in 2006 was 23000" describes a record with data-series = "Total population", time_value = "2006", space_value = "Katakwi District" and value = "23000")

## JUDB Data fields

* dataset_identifier
* data-series_identifier
* time_value
* time_format
* space_value
* space_format
* sector_value
* sector_format
* value

## JUDB Data-Series Fields

* data-series_identifier
* title
* unit_of_measure
* data_source
* notes
* ...etc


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