## Tables

|Table Name|Description|
|---|---|
|JoinedUpDataset|The database (_document_) that conforms to _JUDM_ rules|
|DataSeries|Metadata describing the 'topics' stored in the Data Table|
|Datasets (still-under-development)|Metadata describing all datasets (whether _JUDM_ compatible or not) uploaded to _ODD_|


## Data fields (JoinedUpDataset)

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
|data-series_identifier||Internal key|
|title|Text|A summary description or title that is used to identify the data-series in query selections|
|description|Text|A longer description providing a meaningful definition of the data-series|
|unit_of_measure|A look-up value|A code defining the unit of measure used by all values in this data series|
|tags|Text|A semicolon delimited list of words that define sectors and other key words useful for filtering|
|source|Text|A free text note on the source (or sources) of data|
|note|Text|A free-text note for comments or explanations|

## Datasets Fields

|Field|Format|Definition|
|---|---|---|
|dataset_identifier||Internal key|
|filename|Text|Name of uploaded file|
|title|Text|A summary description or title that is used to identify the dataset in metadata queries|
|description|Text|A longer description providing a meaningful definition of the dataset|
|tags|Text|A semicolon delimited list of words that define sectors and other key words useful for filtering|
|data-series|Text|A semi-colon delimited list of data series contributed to by this dataset|
|source|Text|A free text note on the source (or sources) of data|
|note|Text|A free-text note for comments or explanations|
