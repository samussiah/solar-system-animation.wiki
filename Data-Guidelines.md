The Force Directed Graph Animation accepts [JSON](https://en.wikipedia.org/wiki/JSON) data of the format returned by [`d3.csv()`](https://github.com/d3/d3-3.x-api-reference/blob/master/CSV.md).
The renderer visualizes clinical timelines data with **one row per participant per clinical event** plus the required variables specified below.

## Data structure
one record per participant per event with event start day and end day

## Data specification
required and optional variables:

| Setting | Default | Data Type | Description | Required? |
|:--------|:--------|:----------|:------------|:---------:|
|`id_col`|_id_|**character**|unique identifier variable name|**Yes**|
|`event_col`|_event_|**character**|event type variable name|**Yes**|
|`event_order_col`|_event_order_|**numeric**|event order variable name|**No**|
|`stdy_col`|_stdy_|**numeric**|start day variable name - not required if start date is present|**Yes**|
|`endy_col`|_endy_|**numeric**|end day variable name|**Yes**|
|`dur_col`|_dur_|**numeric**|end day variable name|**No**|
|`seq_col`|_seq_|**numeric**|event type sequence variable name|**Yes**|

## Example data
the first few records of the [test dataset](https://raw.githubusercontent.com/RhoInc/data-library/master/data/clinical-trials/renderer-specific/adtimelines.csv):

| id | event | event_order | stdy | endy | dur | seq |
|:---|:------|:------------|:-----|:-----|:----|:----|
|01-001|Adverse Event|3|57|86|30|1|
|01-001|Adverse Event|3|19|26|8|2|
|01-001|Concomitant Medication|2|1|97|98|3|
|01-001|Enrollment|1|1|1|1|4|
