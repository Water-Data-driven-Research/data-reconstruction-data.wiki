This is documentation of all the raw, unprocessed data loaded by the data loaders.

# Loaded JSON file

## File Naming Convention:

Metadata (station ID, data type, and time period) is encoded in the file name following this pattern:
`[Nature][Type]_00[StationCode]_[StartTime]_[EndTime].json` (e.g., `tf_002222_2010-01_2022-12.json`)

Nature: 
- t (test)
- l (train)

Type:
- r (registered)
- f (processed)
- e (detected)
- v (calculated discharge)

## Example
Example of the raw loaded data:
```
[
  {
    "TsItemList": [
      {
        "UTCTime": "2022-05-10T00:00:00Z",
        "Adat": 2.45
      },
      {
        "UTCTime": "2022-05-10T01:00:00Z",
        "Adat": 2.48
      }
    ]
  }
]
```

## Explanation
It's a list containing a single dictionary. That dictionary has one item with the key `TsItemList` *(Ts standing for time series)*. The value is the time series itself, which consists of dictionaries; one for each time stamp. Each dictionary has two items:
- `UTCTime`: Timestamps follow the ISO 8601 standard formatted as `YYYY-MM-DDTHH:MM:SSZ`:
  - YYYY-MM-DD: Year, month, day
  - T: Separator between date and time
  - HH:MM:SS: Hours, minutes, seconds (24-hour time)
  - Z: UTC time zone designator (Zero UTC offset)
- `Adat`: The data for the given timestamp. There are four kinds of data that can be loaded:
  - registered (m): Data measured by an electric device
  - detected (m): Data from manual visual readings recorded at the river station.
  - processed (m): Data that has been modified by fixing measurement errors like sawtooth, crawl etc...
  - calculated discharge (using processed data) (m<sup>3</sup>/s): the discharge of the river from the previous timestamp until the current one using the processed water level

Further information regarding the data can be found on [this](https://vmservice.vizugy.hu/vmhelp/Index.html) website (Hungarian).