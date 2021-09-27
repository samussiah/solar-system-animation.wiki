The Force-directed Graph library accepts [JSON](https://en.wikipedia.org/wiki/JSON) data in the form of an array with one object per record.  The library expects **one record per individual per state** plus the required variables specified below.

For example, this array contains the first individual's first two states: Home from day 1 to day 270 and Hospitalization from day 271 to day 402.  Home appears at the origin as indicated by its event order value of 0, and at a position of 0°.  Hospitalization appears at the first orbit around the origin and at a position of -45°.  The angle of each orbit corresponds to a position along a 360° circle.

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
|`event_order_var`|_event_order_|**numeric**|order and order of event|**Yes**|
|`event_position_var`|_event_position_|**numeric**|angle of event along orbit|**Yes**|
|`start_timepoint_var`|_stdy_|**numeric**|start day - not required if start date is present|**Yes**|
|`end_timepoint_var`|_endy_|**numeric**|end day|**Yes**|
|`duration_var`|_duration_|**numeric**|duration of event|**No**|
|`colorBy.variable`|`<user-defined>`|**either**|color aesthetic|**No**|
|`sizeBy.variable`|`<user-defined>`|**numeric**|size aesthetic|**No**|
|`shapeBy.variable`|`<user-defined>`|**character**|shape aesthetic|**No**|

## Example data
the first few records of an [example dataset](https://github.com/samussiah/force-directed-graph/blob/master/test-page/data/adverse-event-outcome.csv):

| id | event_order | event | event_position | stdy | endy | color | shape | duration |
|:---|:------------|:------|:---------------|:-----|:-----|:------|:------|:---------|
|1|0|Onset|0|0|1|Onset|Not Treated|2|
|1|1|Severe|45|1|4|Severe|Not Treated|4|
|1|2|Rescue Meds|15|4|26|Severe|Rescue Meds|23|
|1|3|Recovered / Resolved with Sequelae|0|26|38|Severe|Rescue Meds|13|
|1|4|Minor Loss|5|38|38|Severe|Rescue Meds|1|
|2|0|Onset|0|0|1|Onset|Not Treated|2|
|2|1|Moderate|0|1|13|Moderate|Not Treated|13|
|2|2|Standard of Care|0|13|36|Moderate|Standard of Care|24|
|2|3|Not Resolved|20|36|44|Moderate|Standard of Care|9|
|2|4|Minor Gain|-5|44|44|Moderate|Standard of Care|1|

