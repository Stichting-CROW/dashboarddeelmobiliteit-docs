---
title: Zone statistics
description: API's for zone statistics
---

The Dashboard has the functionality to draw microhubs, no-parking areas and zones solely with a monitoring purpose.

For all of these zones the Dashboard tracks statistics about the number of vehicles in the zone and the number of trips starting or ending in a zone with a 5 minute interval.

The Zone Statistics API has three API end points available:

- `https://mds.dashboarddeelmobiliteit.nl/public/zones?{encoded_params}`
- `https://api.deelfietsdashboard.nl/dashboard-api/stats_v2/availability_stats?{params}`
- `https://api.deelfietsdashboard.nl/dashboard-api/stats_v2/rental_stats?{params}`

## All zones

Gets all zones for you available.

Example request:

```
https://mds.dashboarddeelmobiliteit.nl/public/zones
```

Replace `xxxx` with your API key

Available parameters:

- `municipality=GM0599`
- `geography_types=['no_parking', 'stop', 'monitoring']`

Example request:

```
https://mds.dashboarddeelmobiliteit.nl/public/zones?gm_code=GM0599
```

## Parked vehicles

Gets parked vehicles data in an aggregated way.

Example request:

```
https://api.deelfietsdashboard.nl/dashboard-api/stats_v2/availability_stats?aggregation_level=hour&group_by=operator&aggregation_function=MAX&zone_ids=53017&start_time=2023-07-11T00:00:00Z&end_time=2023-07-13T00:00:00Z&apikey=xxxx
```

Available parameters:

- `apikey`
- `aggregation_level`: `5m`, `15m`, `hour`, `day`, `week` or `month`
- `group_by`: `operator`
- `aggregation_function`: `MAX`, `MIN` or `AVG`
- `zone_ids`: comma-separated list of zone ids
- `start_time`
- `end_time`
- `operators` (optional): comma-separated list of operator ids to count in `totals`, for example `check,lime`. Without this parameter all operators are counted.

Example response:

```
{
    "availability_stats": {
        "aggregation_level": "1 hour",
        "values": [
            {
                "check": 1,
                "time": "2023-07-11T08:00:00Z"
            },
            {
                "check": 1,
                "time": "2023-07-11T09:00:00Z"
            },
            {
                "check": 1,
                "time": "2023-07-11T10:00:00Z"
            },
            {
                "baqme": 1,
                "check": 1,
                "time": "2023-07-11T14:00:00Z"
            },
            // ...
        ],
        "totals": [
            {
                "total": 1,
                "time": "2023-07-11T08:00:00Z"
            },
            {
                "total": 1,
                "time": "2023-07-11T09:00:00Z"
            },
            {
                "total": 1,
                "time": "2023-07-11T10:00:00Z"
            },
            {
                "total": 2,
                "time": "2023-07-11T14:00:00Z"
            },
            // ...
        ]
    }
}
```

### How the values are calculated

The number of vehicles in every zone is counted about every 5 minutes. Each count is a measurement.

- `values` has one object per time bucket, with one key per operator. The value is the `aggregation_function` over the measurements in that bucket, of the number of vehicles of that operator in the selected zones. With `MAX` it is the highest number of vehicles of that operator that was parked at the same moment.
- `totals` has one object per time bucket. The value is the `aggregation_function` over the measurements in that bucket, of the number of vehicles of all operators together. With `MAX` it is the highest number of vehicles that was parked in the selected zones at the same moment.

Do not add up the operator values to get a total. Operators usually reach their maximum at different moments, so that sum is higher than the number of vehicles that was ever parked at the same time. For example: if Check has 27 vehicles in a hub in the morning and Lime has 8 in the evening, the operator values for that day are 27 and 8, but `totals` can be 29. Use `totals` instead, for example to determine the capacity a hub needs.

A measurement only stores operators that have at least one vehicle in the zone. With `MIN` and `AVG`, moments without vehicles are therefore not taken into account.

## Rentals

Gets rental data in an aggregated way.

Example request:

```
https://api.deelfietsdashboard.nl/dashboard-api/stats_v2/rental_stats?aggregation_level=day&group_by=operator&aggregation_function=MAX&zone_ids=53017&start_time=2023-07-11T00:00:00Z&end_time=2023-07-13T00:00:00Z&apikey=xxxx
```

Available parameters:

- apikey
- aggregation_level
- group_by
- aggregation_function
- zone_ids
- start_time
- end_time

Example response:

```
{
    "rental_stats": {
        "values": [
            {
                "baqme": {
                    "bicycle": {
                        "rentals_ended": 1,
                        "rentals_started": 1
                    },
                    "car": {
                        "rentals_ended": 0,
                        "rentals_started": 0
                    },
                    "cargo_bicycle": {
                        "rentals_ended": 0,
                        "rentals_started": 0
                    },
                    "moped": {
                        "rentals_ended": 0,
                        "rentals_started": 0
                    },
                    "other": {
                        "rentals_ended": 0,
                        "rentals_started": 0
                    }
                },
                "check": {
                    "bicycle": {
                        "rentals_ended": 0,
                        "rentals_started": 0
                    },
                    "car": {
                        "rentals_ended": 0,
                        "rentals_started": 0
                    },
                    "cargo_bicycle": {
                        "rentals_ended": 0,
                        "rentals_started": 0
                    },
                    "moped": {
                        "rentals_ended": 2,
                        "rentals_started": 2
                    },
                    "other": {
                        "rentals_ended": 0,
                        "rentals_started": 0
                    }
                },
                "time": "2023-07-11T00:00:00Z"
            }
        ]
    }
}
```
