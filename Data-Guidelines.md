The Force-directed Graph library accepts [JSON](https://en.wikipedia.org/wiki/JSON) data in the form of an array with one object per record.  The library expects **one record per individual per state** plus the required variables specified below.

For example, this array contains the first individual's first two states: Home from day 1 to day 270 and Hospitalization from day 271 to day 402.  Home appears at the origin as indicated by its event order value of 0, and at a position of 0°.  Hospitalization appears at the first orbit around the origin and at position of -45°.  The angle of each orbit corresponds to a position along a 360° circle.

```
[
    {
        "id": "0",
        "event": "Home",
        "event_order": 0,
        "event_position": "0",
        "start_timepoint": 1,
        "end_timepoint": 270
    },
    {
        "id": "0",
        "event": "Hospitalization",
        "event_order": 1,
        "event_position": "-45",
        "start_timepoint": 271,
        "end_timepoint": 302
    },
    ...
]
```

## Data structure
one record per individual per state with the start and end timepoints of the state

## Data specification
required and optional variables:

| Setting | Default | Data Type | Description | Required? |
|:--------|:--------|:----------|:------------|:---------:|
|`id_var`|_id_|**character**|unique identifier of each individual|**Yes**|
|`event_var`|_event_|**character**|label of event type|**Yes**|
|`event_order_var`|_event_order_|**numeric**|order and order of event|**No**|
|`event_position_var`|_event_position_|**numeric**|angle of event along orbit|**No**|
|`start_timepoint_var`|_stdy_|**numeric**|start day - not required if start date is present|**Yes**|
|`end_timepoint_var`|_endy_|**numeric**|end day|**Yes**|
|`duration_var`|_duration_|**numeric**|duration of event|**No**|
|`colorBy.variable`|`<user-defined>`|**either**|color aesthetic|**No**|
|`sizeBy.variable`|`<user-defined>`|**numeric**|size aesthetic|**No**|
|`shapeBy.variable`|`<user-defined>`|**character**|shape aesthetic|**No**|

## Example data
the first few records of the [test dataset](https://raw.githubusercontent.com/RhoInc/data-library/master/data/clinical-trials/renderer-specific/adtimelines.csv):

| id | event | event_order | stdy | endy |
|:---|:------|:------------|:-----|:-----|
|01-001|Adverse Event|3|57|86|
|01-001|Adverse Event|3|19|26|
|01-001|Concomitant Medication|2|1|97|
|01-001|Enrollment|1|1|1|


