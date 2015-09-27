# /rest/api/1/timetable/modules

Type | Mandatory | Params | Input | Default
-----|-------------|------|--------|-------------
Query | Yes | group | The study group. (e.g. IF, IF6, IF1A, IB, IC3,...) | - 

### Sample Result for /rest/api/1/timetable/modules?group=ic3

```json
[
    {
        "group": {
            "study": "IC",
            "semester": "_3",
            "letter": null
        },
        "module": {
            "id": "softwareengineeringi",
            "name": "Software Engineering I"
        },
        "teacher": {
            "id": "hammerschallulrike",
            "name": "Prof. Dr. Hammerschall Ulrike"
        },
        "groups": [
            1,
            2,
            3
        ]
    },
    {
        "group": {
            "study": "IC",
            "semester": "_3",
            "letter": null
        },
        "module": {
            "id": "wahrscheinlichkeitstheorieundstatistik",
            "name": "Wahrscheinlichkeitstheorie und Statistik"
        },
        "teacher": {
            "id": "leitnermartin",
            "name": "Prof. Dr. Leitner Martin"
        },
        "groups": []
    },
    {
        "group": {
            "study": "IC",
            "semester": "_3",
            "letter": null
        },
        "module": {
            "id": "algorithmenunddatenstruktureni",
            "name": "Algorithmen und Datenstrukturen I"
        },
        "teacher": {
            "id": "fischermax",
            "name": "Prof. Dr. Fischer Max"
        },
        "groups": [
            1,
            2
        ]
    },
    {
        "group": {
            "study": "IC",
            "semester": "_3",
            "letter": null
        },
        "module": {
            "id": "operationsresearch",
            "name": "Operations Research"
        },
        "teacher": {
            "id": "eichsoellneredda",
            "name": "Prof. Dr. Eich-Soellner Edda"
        },
        "groups": []
    },
    {
        "group": {
            "study": "IC",
            "semester": "_3",
            "letter": null
        },
        "module": {
            "id": "differentialrechnunginrnunddifferentialgleichungen",
            "name": "Differentialrechnung in Rn und Differentialgleichungen"
        },
        "teacher": {
            "id": "hoerwickjosef",
            "name": "Prof. Dr. Hörwick Josef"
        },
        "groups": []
    },
    {
        "group": {
            "study": "IC",
            "semester": "_3",
            "letter": null
        },
        "module": {
            "id": "numerischemathematik",
            "name": "Numerische Mathematik"
        },
        "teacher": {
            "id": "fischerrainer",
            "name": "Prof. Dr. Fischer Rainer"
        },
        "groups": [
            1,
            2,
            3
        ]
    }
]
```