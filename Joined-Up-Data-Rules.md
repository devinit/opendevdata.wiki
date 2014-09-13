* Every data record MUST contain a **time_value** that MUST conform to the format specified by its **time_format**. (Valid formats are eg. year, quarter, month)
* Every data record MUST contain a **space_value** that MUST conform to a valid, coded value specified by its **space_format**. (Valid formats are eg. Region, District, County, Sub-County, Parish, Village, Installation)
* Every data record MUST contain a **data-series_identifier** that references a valid data-series that has been recorded in the _JUDB_
* Every data record MUST contain a numeric **value** which conforms to a unit of measure defined by the data series record.
* Any data record MAY contain a sector_value that MUST conform to a valid value specified by its sector_format
