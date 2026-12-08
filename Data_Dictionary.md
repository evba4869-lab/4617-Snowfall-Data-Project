## snotel_daily.csv (SNOTEL Measurements)

| Field | Meaning |
| --- | --- |
| `resort` | Vail, Copper, or Loveland |
| `station` | SNOTEL station name |
| `triplet` | SNOTEL station ID (e.g. 842:CO:SNTL) |
| `date` | Date of the reading |
| `depth_in` | Snow depth on the ground (inches) |
| `swe_in` | Snow water equivalent: water in the snowpack (inches) |
| `depth_change_in` | Change in snow depth since the day before (inches) |
| `new_snow_in` | Estimated new snow: rise in depth since the day before, 0 if it fell (inches) |
| `swe_change_in` | Change in SWE since the day before (inches) |


## all_resort_reports.csv (Wayback Machine)

| Field | Meaning |
| --- | --- |
| `resort` | Vail, Copper, or Loveland |
| `date` | Date of the snow report |
| `resort_new_snow_in` | 24-hour new snow reported by the resort |
| `method` | How the number was read from the archived page |
| `file` | Name of the saved archived page |
| `source` | Where the report came from: resort site or OnTheSnow |
| `domain` | OnTheSnow website used |
| `timestamp` | When the Wayback Machine saved the page (UTC) |
