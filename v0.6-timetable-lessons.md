# /rest/api/1/timetable/lessons

Type | Mandatory | Params | Input | Default
-----|-------------|------|--------|-------------
Query | Yes | group | The study group. (e.g. IF, IF6, IF1A, IB, IC3,...) | -
Query | Yes | module | The module id. | -
Query | Yes | teacher | The teacher id. | -
Query | No | pk | The practical course number. | 0

### Sample Result for /rest/api/1/timetable/lessons?group=ic3&module=softwareengineeringi&teacher=hammerschallulrike&pk=1

```json
[
    {
        "day": "THURSDAY",
        "hour": 10,
        "minute": 0,
        "room": "r0058",
        "suffix": "",
        "module": {
            "id": "softwareengineeringi",
            "name": "Software Engineering I"
        },
        "teacher": {
            "id": "hammerschallulrike",
            "name": "Prof. Dr. Hammerschall Ulrike"
        }
    },
    {
        "day": "THURSDAY",
        "hour": 11,
        "minute": 45,
        "room": "r1010a",
        "suffix": "Praktikum, 1. Teilgruppe",
        "module": {
            "id": "softwareengineeringi",
            "name": "Software Engineering I"
        },
        "teacher": {
            "id": "hammerschallulrike",
            "name": "Prof. Dr. Hammerschall Ulrike"
        }
    }
]
```