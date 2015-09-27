# /rest/api/1/lostandfound

Type | Mandatory | Param | Input | Default
-----|-----------|-------|-------|---------
Query | No | search | User input text... | none

### Sample Result for /rest/api/lostandfound

```json
[
    {
        "subject": "Brille, Farbe Silber, gefunden",
        "date": 1438293600000
    },
    {
        "subject": "Casio Rechner",
        "date": 1433714400000
    },
    {
        "subject": "Casio Rechner noch einer",
        "date": 1436220000000
    },
    {
        "subject": "Damenring- silber",
        "date": 1396908000000
    },
    {
        "subject": "Handy",
        "date": 1436306400000
    },
    ...
]
```

### Sample Result for /rest/api/lostandfound?search=USB

```json
[
    {
        "subject": "Ladegerät-USB",
        "date": 1413410400000
    },
    {
        "subject": "USB-Stecker für Handy etc.",
        "date": 1429048800000
    },
    {
        "subject": "USB Stick mit RSA SecurID",
        "date": 1434578400000
    },
    {
        "subject": "USB-STick silber schwarz, abgenutze rote Schrift",
        "date": 1436392800000
    },
    {
        "subject": "USB Stick Snipe",
        "date": 1433714400000
    },
    ...
]
```