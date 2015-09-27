# /rest/api/1/room

Type | Mandatory | Params | Input | Default
-----|-------------|------|--------|-------------
Query | No | type | ALL, AUDITORIUM, LABORATORY, LOUNGE | ALL
Query | No | day | MONDAY, TUESDAY, WEDNESDAY, THURSDAY, FRIDAY, SATURDAY, SUNDAY | MONDAY
Query | No | hour | 0 - 23 | 8
Query | No | minute | 0 - 59 | 0

### Sample Result for /rest/api/1/room

```json
[
    {
        "name": "R1.008",
        "hour": 13,
        "minute": 15
    },
    {
        "name": "R1.007",
        "hour": 9,
        "minute": 45
    },
    {
        "name": "R1.009",
        "hour": 22,
        "minute": 0
    },
    {
        "name": "R2.016",
        "hour": 22,
        "minute": 0
    },
    ...
]

```

### Sample Result for /rest/api/1/room?type=AUDITORIUM&day=TUESDAY&hour=13&minute=15

```json
[
    {
        "name": "R2.016",
        "hour": 22,
        "minute": 0
    },
    {
        "name": "R1.006",
        "hour": 22,
        "minute": 0
    },
    {
        "name": "R2.018",
        "hour": 22,
        "minute": 0
    },
    {
        "name": "R1.087",
        "hour": 22,
        "minute": 0
    },
    ...
]

```