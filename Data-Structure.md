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


