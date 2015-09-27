# /rest/api/1/person

Type | Mandatory | Param | Input | Default
-----|-----------|-------|-------|---------
Query | Yes | id | The person id. | - 

### Sample Result for /rest/api/1/person?id=abmayrthomas

```json
{
    "id": "abmayrthomas",
    "lastName": "Abmayr",
    "firstName": "Thomas",
    "sex": "MALE",
    "title": "Dr.",
    "faculty": "_08",
    "status": "PROFESSOR",
    "hidden": true,
    "email": "removed",
    "website": "http://www.geo.hm.edu/die_fakultaet/ansprechpartner/profile/profdrthomasabmayr/index.de.html",
    "phone": "3700-2645",
    "function": "",
    "focus": "Computer Vision; Multisensor Navigation; Terrestrisches Laserscanning",
    "publication": "",
    "office": "",
    "emailOptin": true,
    "referenceOptin": true,
    "officeHourWeekday": "FRIDAY",
    "officeHourTime": "10:00",
    "officeHourRoom": "",
    "officeHourComment": "Raum: F 110a (Karlstraße)",
    "einsichtDate": "",
    "einsichtTime": "",
    "einsichtRoom": "r0009",
    "einsichtComment": "im F-Gebäude, Raum 110a, Karlstr. 6 von 9:00 bis 12:00"
}
```