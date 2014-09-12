## Definitions

* **OpenDevData** (_ODD_) is our data portal that contains datasets and a Joined Up Database
* The **Joined Up Data Model** _JUDM_ is a set of rules that must be conformed to in order for the joining up process to take place.
* **Joined Up Database** (_JUDB_) refers to the repository that contains data the conforms to our joined up data model. 
* A **dataset** is a standalone table of data uploaded to _ODD_. It is defined by the metadata entered when it is uploaded. It has no structural link to _JUDB_.
* A **data-series** in the _JUDB_ is a collection of values describing a uniquely defined statistical or financial observation.
* A **data record** in the _JUDB_ contains a single, observed numeric value defined at minimum by a data-series, a time_value and a space_value. ( eg. "The total population of Katakwi District in 2006 was 23000" describes a record with data-series = "Total population", time_value = "2006", space_value = "Katakwi District" and value = "23000")

## _JUDM_ Rules
* Every data record MUST contain a **time_value** that MUST conform to the format specified by its **time_format**. (Valid formats are eg. year, quarter, month)
* Every data record MUST contain a **space_value** that MUST conform to a valid, coded value specified by its **space_format**. (Valid formats are eg. Region, District, County, Sub-County, Parish, Village, Installation)
* Every data record MUST contain a **data-series_identifier** that references a valid data-series that has been recorded in the _JUDB_
* Every data record MUST contain a numeric **value** which conforms to a unit of measure defined by the data series record.
* Any data record MAY contain a sector_value that MUST conform to a valid value specified by its sector_format

## Adding data to the _JUDB_
