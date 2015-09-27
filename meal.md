# /rest/api/1/meal

Type | Mandatory | Param | Input | Default
-----|-----------|-------|-------|---------
Query | Yes | location | MENSA_LEOPOLDSTRASSE / MENSA_MARTINSRIED / MENSA_GROSSHADERN / MENSA_ARCISSTRASSE / MENSA_GARCHING / MENSA_WEIHENSTEPHAN / MENSA_LOTHSTRASSE / MENSA_PASING / STUBISTRO_MENSA_ROSENHEIM / STUCAFE_ADALBERSTRASSE / STUCAFE_MENSA_GARCHING / STUCAFE_MENSA_WST / STUCAFE_AKADEMIE / STUCAFE_BOLTZMANNSTRASSE / STUCAFE_KARLSTRASSE / STUCAFE_PASING | -

### Sample Result for /rest/api/1/meal?location=MENSA_LOTHSTRASSE

```json
[
    {
        "date": 1443650400000,
        "type": "VEGAN",
        "name": "Buntes Pfannengemüse   ",
        "additives": []
    },
    {
        "date": 1443650400000,
        "type": "MEAT",
        "name": "Münchner Krustenbraten mit Biersauce    ",
        "additives": [
            "PIG",
            "ALCOHOL"
        ]
    },
    {
        "date": 1443650400000,
        "type": "MEAT",
        "name": "Bio-Chili con carne   ",
        "additives": [
            "BEEF",
            "PIG"
        ]
    },
    {
        "date": 1443736800000,
        "type": "VEGAN",
        "name": "Indisches Linsencurry   ",
        "additives": []
    },
    {
        "date": 1443736800000,
        "type": "MEATLESS",
        "name": "Dampfnudel mit Vanillesauce   ",
        "additives": []
    },
    {
        "date": 1443736800000,
        "type": "MEAT",
        "name": "Seelachsfilet (MSC) Müllerin, Zitronensauce   ",
        "additives": [
            "DYE"
        ]
    }
]
```