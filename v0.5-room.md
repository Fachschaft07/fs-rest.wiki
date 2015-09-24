# /rest/api/room

Type | Params | Input
-----|-------------|---------------------------
Query | day | mo, di, mi, do, fr, sa, so
Query | time | 8:15, 10:00, 11:45, 13:30, ...

### Sample Result for /rest/api/room?day=di&time=10:00

```json
[
  {
    "name": "R2.018",
    "capacity": 16,
    "freeUntilEnd": "LESSON_8"
  },
  {
    "name": "R0.005",
    "capacity": 35,
    "freeUntilEnd": "LESSON_4"
  },
  {
    "name": "R0.058",
    "capacity": 120,
    "freeUntilEnd": "LESSON_2"
  },
  {
    "name": "R0.012",
    "capacity": 46,
    "freeUntilEnd": "LESSON_3"
  },
  {
    "name": "R3.014",
    "capacity": 14,
    "freeUntilEnd": "LESSON_2"
  },
  {
    "name": "R3.013",
    "capacity": 14,
    "freeUntilEnd": "LESSON_4"
  }
]
```