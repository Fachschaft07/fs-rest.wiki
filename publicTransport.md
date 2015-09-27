# /rest/api/1/publicTransport

Type | Mandatory | Param | Input | Default
-----|-----------|-------|-------|---------
Query | Yes | location | PASING / LOTHSTR | - 

### Sample Result for /rest/api/1/publicTransport?location=LOTHSTR

```json
[
   {
      "line":"22",
      "destination":"Karlsplatz (Stachus)  ",
      "departure":1436283180000
   },
   {
      "line":"21",
      "destination":"Karlsplatz (Stachus)  ",
      "departure":1436283360000
   },
   {
      "line":"21",
      "destination":"Westfriedhof  ",
      "departure":1436283360000
   },
   {
      "line":"20",
      "destination":"Moosach Bf.  ",
      "departure":1436283480000
   },
   ...
]
```