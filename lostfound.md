# /rest/api/lostandfound

Type | Params | Input
-----|-------------|---------------------------
Query | search | User input text...

> The **contact** field will be replaced by an more specific person object

### Sample Result for /rest/api/lostandfound?search=USB

```json
[
    {
        "id": "ladegeraetusb20141016",
        "subject": "Ladegerät-USB",
        "date": 1413410400000
    },
    {
        "id": "usbsteckerfuerhandyetc20150415",
        "subject": "USB-Stecker für Handy etc.",
        "date": 1429048800000
    },
    {
        "id": "usbstickmitrsasecurid20150618",
        "subject": "USB Stick mit RSA SecurID",
        "date": 1434578400000
    },
    {
        "id": "usbsticksilberschwarzabgenutzeroteschrift20150709",
        "subject": "USB-STick silber schwarz, abgenutze rote Schrift",
        "date": 1436392800000
    },
    {
        "id": "usbsticksnipe20150608",
        "subject": "USB Stick Snipe",
        "date": 1433714400000
    },
    {
        "id": "usbsticksverschiedenemarken20150415",
        "subject": "USB Sticks-verschiedene Marken",
        "date": 1429048800000
    },
    {
        "id": "usbsticktranscendweissmitgruenemschieber20150602",
        "subject": "USB-Stick Transcend weiß mit grünem Schieber",
        "date": 1433196000000
    },
    {
        "id": "usbstickverbatim20150521",
        "subject": "USB-Stick Verbatim",
        "date": 1432159200000
    },
    {
        "id": "usbstickweiss20150423",
        "subject": "USB-Stick weiß",
        "date": 1429740000000
    }
]
```