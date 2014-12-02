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


## Workflow

**Step 1**

User chooses the types of Data. After choosing the types, there have to have at least 3 types:
* time (one time)
* space (one time)
* dataseies (one or more)


**Step  2**

User chooses the time and space formats of data


**Step 3**

Dataseries are identified. For each data series they can be faced with 2 options:

* Has someone created the dataseries? (search by friendly name)
* Create a new data series

[FYI: Dataseries can contain more than one joinedup dataset]

**step 4**
Utilities to convert to right formats

**step 5**
Validation

**step 6**
Import into database (or transition `pending` from `true` to `false`)