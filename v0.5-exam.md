# /rest/api/calendar/exam

Type | Params | Input
-----|-------------|---------------------------
Query | module | The name of a module-code.
Query | study | The study type. (e.g. IF, IB, IC,...)

### Sample Result for /rest/api/calendar/exam?module=compiler

```json
[
  {
    "code": "060",
    "study": "IC",
    "module": {
      "name": "Compiler",
      "credits": 5,
      "sws": 4,
      "responsible": {
        "id": "schiedermeierreinhard",
        "lastName": "Schiedermeier",
        "firstName": "Reinhard",
        "sex": "MALE",
        "title": "Prof. Dr.",
        "faculty": "_07",
        "status": "PROFESSOR",
        "hidden": true,
        "email": "removed",
        "website": "http://sol.cs.hm.edu/rs",
        "phone": "3717",
        "function": "Labor Java-Entwicklung",
        "focus": "Programmiersprachen;Compiler",
        "publication": "Programmieren mit Java - Eine methodische Einführung http://sol.cs.hm.edu/4031;
Programmieren mit Java II http://sol.cs.hm.edu/4129;
Das Java-Praktikum http://sol.cs.hm.edu/dpunkt-java-praktikum",
        "office": "r4028",
        "emailOptin": true,
        "referenceOptin": true,
        "officeHourWeekday": "THURSDAY",
        "officeHourTime": "10:30",
        "officeHourRoom": "",
        "officeHourComment": "Anmeldung per E-Mail erbeten",
        "einsichtDate": "2015-07-31",
        "einsichtTime": "08:15",
        "einsichtRoom": "",
        "einsichtComment": ""
      },
      "teachers": [
        {
          "id": "braunoliver",
          "lastName": "Braun",
          "firstName": "Oliver",
          "sex": "MALE",
          "title": "Prof. Dr.",
          "faculty": "_07",
          "status": "PROFESSOR",
          "hidden": true,
          "email": "removed",
          "website": "http://ob.cs.hm.edu/",
          "phone": "3790",
          "function": "Lehrbeauftragtenansprechpartner und -betreuer;",
          "focus": "",
          "publication": "",
          "office": "r3032",
          "emailOptin": true,
          "referenceOptin": true,
          "officeHourWeekday": "THURSDAY",
          "officeHourTime": "14:15",
          "officeHourRoom": "",
          "officeHourComment": "Anmeldung per E-Mail erforderlich. Keine feste Sprechzeit in der vorlesungsfreuen Zeit.",
          "einsichtDate": "",
          "einsichtTime": "",
          "einsichtRoom": "",
          "einsichtComment": ""
        },
        {
          "id": "moenckeulrich",
          "lastName": "Möncke",
          "firstName": "Ulrich",
          "sex": "MALE",
          "title": "Prof. Dr.",
          "faculty": "_07",
          "status": "PROFESSOR",
          "hidden": true,
          "email": "removed",
          "website": "http://www.cs.hm.edu/~moencke",
          "phone": "3731",
          "function": "Datenschutzbeauftragter der Hochschule München; Senator",
          "focus": "Compiler; Software Engineering; Datenschutz; Rechtsinformatik",
          "publication": "",
          "office": "r4028",
          "emailOptin": true,
          "referenceOptin": true,
          "officeHourWeekday": "THURSDAY",
          "officeHourTime": "10:15",
          "officeHourRoom": "",
          "officeHourComment": "",
          "einsichtDate": "",
          "einsichtTime": "",
          "einsichtRoom": "",
          "einsichtComment": "10.00-11.00"
        },
        {
          "id": "ruckertmartin",
          "lastName": "Ruckert",
          "firstName": "Martin",
          "sex": "MALE",
          "title": "Prof. Dr.",
          "faculty": "_07",
          "status": "PROFESSOR",
          "hidden": true,
          "email": "removed",
          "website": "http://www.cs.hm.edu/~ruckert",
          "phone": "3730",
          "function": "",
          "focus": "MMIX; Programmiersprachen; Formale Methoden; Hardware Simulation",
          "publication": "Das MMIX Buch; Understanding MP3; The MMIX Supplement",
          "office": "r4027",
          "emailOptin": true,
          "referenceOptin": true,
          "officeHourWeekday": "THURSDAY",
          "officeHourTime": "15:15",
          "officeHourRoom": "",
          "officeHourComment": "während der Vorlesungszeit, sonst nach Vereinbarung.",
          "einsichtDate": "",
          "einsichtTime": "",
          "einsichtRoom": "",
          "einsichtComment": ""
        },
        {
          "id": "schiedermeierreinhard",
          "lastName": "Schiedermeier",
          "firstName": "Reinhard",
          "sex": "MALE",
          "title": "Prof. Dr.",
          "faculty": "_07",
          "status": "PROFESSOR",
          "hidden": true,
          "email": "removed",
          "website": "http://sol.cs.hm.edu/rs",
          "phone": "3717",
          "function": "Labor Java-Entwicklung",
          "focus": "Programmiersprachen;Compiler",
          "publication": "Programmieren mit Java - Eine methodische Einführung http://sol.cs.hm.edu/4031;
Programmieren mit Java II http://sol.cs.hm.edu/4129;
Das Java-Praktikum http://sol.cs.hm.edu/dpunkt-java-praktikum",
          "office": "r4028",
          "emailOptin": true,
          "referenceOptin": true,
          "officeHourWeekday": "THURSDAY",
          "officeHourTime": "10:30",
          "officeHourRoom": "",
          "officeHourComment": "Anmeldung per E-Mail erbeten",
          "einsichtDate": "2015-07-31",
          "einsichtTime": "08:15",
          "einsichtRoom": "",
          "einsichtComment": ""
        }
      ],
      "languages": [
        "de",
        "en"
      ],
      "teachingForm": "LECTORS_PLACEMENT",
      "expenditure": "30 Präsenzstunden Vorlesung, 30 Präsenzstunden Praktikum, 45 Stunden Vor-/Nachbereitung des Praktikums, 45 Stunden Nachbereitung der Vorlesung und Prüfungsvorbereitung",
      "requirements": "Theoretische Informatik I (IF-I-B-205),
Softwareentwicklung I (IF-I-B-104) und II (IF-I-B-204),
Algorithmen und Datenstrukturen I (IF-I-B-301)",
      "goals": ".Die Fähigkeit, Algorithmen und Methoden des Compilerbaus zur Lösung von Problemen
bei der Entwicklung von Software einzusetzen;
.Die Kenntnis von Strukturen von Programmiersprachen,
ihrer konzeptionellen Möglichkeiten und Grenzen;
.Die Umsetzung dieser Strukturen in einem Compiler oder Interpreter.
.",
      "content": "Die Bausteine eines typischen Compilers, deren
Algorithmen und Datenstrukturen:
.Lexikalische und syntaktische Analyse
.Semantische Analyse
.Generierung von Zwischencode
.Optimierungstechniken
.Nicht-Standard-Anwendungen z.B. in Bioinformatik oder Linguistik.
.",
      "media": "Tafel, Folien oder Beamer",
      "literature": "3-540-61692-6
0321486811",
      "program": "IF",
      "modulCodes": [
        {
          "modul": "compiler",
          "regulation": "ic19700101",
          "offer": "ALL",
          "services": "spln",
          "code": "IF-S-B-I02",
          "semesters": ["_7"],
          "curriculum": "Fach der Wahlpflichtfachgruppe Informatik"
        },
        {
          "modul": "compiler",
          "regulation": "ic20121001",
          "offer": "ALL",
          "services": "spln",
          "code": "IF-S-B-I02",
          "semesters": ["_7"],
          "curriculum": "Fach der Wahlpflichtfachgruppe Informatik"
        },
        {
          "modul": "compiler",
          "regulation": "ic20161001",
          "offer": "ALL",
          "services": "spln",
          "code": "IF-S-B-I02",
          "semesters": ["_7"],
          "curriculum": "Fach der Wahlpflichtfachgruppe Informatik"
        },
        {
          "modul": "compiler",
          "regulation": "if19700101",
          "offer": "ALL",
          "services": "spln",
          "code": "IF-I-B-701",
          "semesters": ["_7"],
          "curriculum": "Pflichtfach"
        },
        {
          "modul": "compiler",
          "regulation": "if20121001",
          "offer": "SUMMER_SEMESTER",
          "services": "spln",
          "code": "IF-I-B-402",
          "semesters": ["_4"],
          "curriculum": "Pflichtfach"
        }
      ]
    },
    "subtitle": "",
    "references": ["IF"],
    "examiners": [{
        "id": "ruckertmartin",
        "lastName": "Ruckert",
        "firstName": "Martin",
        "sex": "MALE",
        "title": "Prof. Dr.",
        "faculty": "_07",
        "status": "PROFESSOR",
        "hidden": true,
        "email": "removed",
        "website": "http://www.cs.hm.edu/~ruckert",
        "phone": "3730",
        "function": "",
        "focus": "MMIX; Programmiersprachen; Formale Methoden; Hardware Simulation",
        "publication": "Das MMIX Buch; Understanding MP3; The MMIX Supplement",
        "office": "r4027",
        "emailOptin": true,
        "referenceOptin": true,
        "officeHourWeekday": "THURSDAY",
        "officeHourTime": "15:15",
        "officeHourRoom": "",
        "officeHourComment": "während der Vorlesungszeit, sonst nach Vereinbarung.",
        "einsichtDate": "",
        "einsichtTime": "",
        "einsichtRoom": "",
        "einsichtComment": ""
      }],
    "rooms": [
      "r1006",
      "r1046"
    ],
    "type": "WRITTEN_EXAMINATION_90",
    "material": "alle eigenen",
    "allocation": "ELECTIVE_COURSE_COMPUTER_SCIENCE",
    "date": 1436862600000
  },
  {
    "code": "060",
    "study": "IF",
    "module": {
      "name": "Compiler",
      "credits": 5,
      "sws": 4,
      "responsible": {
        "id": "schiedermeierreinhard",
        "lastName": "Schiedermeier",
        "firstName": "Reinhard",
        "sex": "MALE",
        "title": "Prof. Dr.",
        "faculty": "_07",
        "status": "PROFESSOR",
        "hidden": true,
        "email": "removed",
        "website": "http://sol.cs.hm.edu/rs",
        "phone": "3717",
        "function": "Labor Java-Entwicklung",
        "focus": "Programmiersprachen;Compiler",
        "publication": "Programmieren mit Java - Eine methodische Einführung http://sol.cs.hm.edu/4031;
Programmieren mit Java II http://sol.cs.hm.edu/4129;
Das Java-Praktikum http://sol.cs.hm.edu/dpunkt-java-praktikum",
        "office": "r4028",
        "emailOptin": true,
        "referenceOptin": true,
        "officeHourWeekday": "THURSDAY",
        "officeHourTime": "10:30",
        "officeHourRoom": "",
        "officeHourComment": "Anmeldung per E-Mail erbeten",
        "einsichtDate": "2015-07-31",
        "einsichtTime": "08:15",
        "einsichtRoom": "",
        "einsichtComment": ""
      },
      "teachers": [
        {
          "id": "braunoliver",
          "lastName": "Braun",
          "firstName": "Oliver",
          "sex": "MALE",
          "title": "Prof. Dr.",
          "faculty": "_07",
          "status": "PROFESSOR",
          "hidden": true,
          "email": "removed",
          "website": "http://ob.cs.hm.edu/",
          "phone": "3790",
          "function": "Lehrbeauftragtenansprechpartner und -betreuer;",
          "focus": "",
          "publication": "",
          "office": "r3032",
          "emailOptin": true,
          "referenceOptin": true,
          "officeHourWeekday": "THURSDAY",
          "officeHourTime": "14:15",
          "officeHourRoom": "",
          "officeHourComment": "Anmeldung per E-Mail erforderlich. Keine feste Sprechzeit in der vorlesungsfreuen Zeit.",
          "einsichtDate": "",
          "einsichtTime": "",
          "einsichtRoom": "",
          "einsichtComment": ""
        },
        {
          "id": "moenckeulrich",
          "lastName": "Möncke",
          "firstName": "Ulrich",
          "sex": "MALE",
          "title": "Prof. Dr.",
          "faculty": "_07",
          "status": "PROFESSOR",
          "hidden": true,
          "email": "removed",
          "website": "http://www.cs.hm.edu/~moencke",
          "phone": "3731",
          "function": "Datenschutzbeauftragter der Hochschule München; Senator",
          "focus": "Compiler; Software Engineering; Datenschutz; Rechtsinformatik",
          "publication": "",
          "office": "r4028",
          "emailOptin": true,
          "referenceOptin": true,
          "officeHourWeekday": "THURSDAY",
          "officeHourTime": "10:15",
          "officeHourRoom": "",
          "officeHourComment": "",
          "einsichtDate": "",
          "einsichtTime": "",
          "einsichtRoom": "",
          "einsichtComment": "10.00-11.00"
        },
        {
          "id": "ruckertmartin",
          "lastName": "Ruckert",
          "firstName": "Martin",
          "sex": "MALE",
          "title": "Prof. Dr.",
          "faculty": "_07",
          "status": "PROFESSOR",
          "hidden": true,
          "email": "removed",
          "website": "http://www.cs.hm.edu/~ruckert",
          "phone": "3730",
          "function": "",
          "focus": "MMIX; Programmiersprachen; Formale Methoden; Hardware Simulation",
          "publication": "Das MMIX Buch; Understanding MP3; The MMIX Supplement",
          "office": "r4027",
          "emailOptin": true,
          "referenceOptin": true,
          "officeHourWeekday": "THURSDAY",
          "officeHourTime": "15:15",
          "officeHourRoom": "",
          "officeHourComment": "während der Vorlesungszeit, sonst nach Vereinbarung.",
          "einsichtDate": "",
          "einsichtTime": "",
          "einsichtRoom": "",
          "einsichtComment": ""
        },
        {
          "id": "schiedermeierreinhard",
          "lastName": "Schiedermeier",
          "firstName": "Reinhard",
          "sex": "MALE",
          "title": "Prof. Dr.",
          "faculty": "_07",
          "status": "PROFESSOR",
          "hidden": true,
          "email": "removed",
          "website": "http://sol.cs.hm.edu/rs",
          "phone": "3717",
          "function": "Labor Java-Entwicklung",
          "focus": "Programmiersprachen;Compiler",
          "publication": "Programmieren mit Java - Eine methodische Einführung http://sol.cs.hm.edu/4031;
Programmieren mit Java II http://sol.cs.hm.edu/4129;
Das Java-Praktikum http://sol.cs.hm.edu/dpunkt-java-praktikum",
          "office": "r4028",
          "emailOptin": true,
          "referenceOptin": true,
          "officeHourWeekday": "THURSDAY",
          "officeHourTime": "10:30",
          "officeHourRoom": "",
          "officeHourComment": "Anmeldung per E-Mail erbeten",
          "einsichtDate": "2015-07-31",
          "einsichtTime": "08:15",
          "einsichtRoom": "",
          "einsichtComment": ""
        }
      ],
      "languages": [
        "de",
        "en"
      ],
      "teachingForm": "LECTORS_PLACEMENT",
      "expenditure": "30 Präsenzstunden Vorlesung, 30 Präsenzstunden Praktikum, 45 Stunden Vor-/Nachbereitung des Praktikums, 45 Stunden Nachbereitung der Vorlesung und Prüfungsvorbereitung",
      "requirements": "Theoretische Informatik I (IF-I-B-205),
Softwareentwicklung I (IF-I-B-104) und II (IF-I-B-204),
Algorithmen und Datenstrukturen I (IF-I-B-301)",
      "goals": ".Die Fähigkeit, Algorithmen und Methoden des Compilerbaus zur Lösung von Problemen
bei der Entwicklung von Software einzusetzen;
.Die Kenntnis von Strukturen von Programmiersprachen,
ihrer konzeptionellen Möglichkeiten und Grenzen;
.Die Umsetzung dieser Strukturen in einem Compiler oder Interpreter.
.",
      "content": "Die Bausteine eines typischen Compilers, deren
Algorithmen und Datenstrukturen:
.Lexikalische und syntaktische Analyse
.Semantische Analyse
.Generierung von Zwischencode
.Optimierungstechniken
.Nicht-Standard-Anwendungen z.B. in Bioinformatik oder Linguistik.
.",
      "media": "Tafel, Folien oder Beamer",
      "literature": "3-540-61692-6
0321486811",
      "program": "IF",
      "modulCodes": [
        {
          "modul": "compiler",
          "regulation": "ic19700101",
          "offer": "ALL",
          "services": "spln",
          "code": "IF-S-B-I02",
          "semesters": ["_7"],
          "curriculum": "Fach der Wahlpflichtfachgruppe Informatik"
        },
        {
          "modul": "compiler",
          "regulation": "ic20121001",
          "offer": "ALL",
          "services": "spln",
          "code": "IF-S-B-I02",
          "semesters": ["_7"],
          "curriculum": "Fach der Wahlpflichtfachgruppe Informatik"
        },
        {
          "modul": "compiler",
          "regulation": "ic20161001",
          "offer": "ALL",
          "services": "spln",
          "code": "IF-S-B-I02",
          "semesters": ["_7"],
          "curriculum": "Fach der Wahlpflichtfachgruppe Informatik"
        },
        {
          "modul": "compiler",
          "regulation": "if19700101",
          "offer": "ALL",
          "services": "spln",
          "code": "IF-I-B-701",
          "semesters": ["_7"],
          "curriculum": "Pflichtfach"
        },
        {
          "modul": "compiler",
          "regulation": "if20121001",
          "offer": "SUMMER_SEMESTER",
          "services": "spln",
          "code": "IF-I-B-402",
          "semesters": ["_4"],
          "curriculum": "Pflichtfach"
        }
      ]
    },
    "subtitle": "",
    "references": {},
    "examiners": [{
        "id": "ruckertmartin",
        "lastName": "Ruckert",
        "firstName": "Martin",
        "sex": "MALE",
        "title": "Prof. Dr.",
        "faculty": "_07",
        "status": "PROFESSOR",
        "hidden": true,
        "email": "removed",
        "website": "http://www.cs.hm.edu/~ruckert",
        "phone": "3730",
        "function": "",
        "focus": "MMIX; Programmiersprachen; Formale Methoden; Hardware Simulation",
        "publication": "Das MMIX Buch; Understanding MP3; The MMIX Supplement",
        "office": "r4027",
        "emailOptin": true,
        "referenceOptin": true,
        "officeHourWeekday": "THURSDAY",
        "officeHourTime": "15:15",
        "officeHourRoom": "",
        "officeHourComment": "während der Vorlesungszeit, sonst nach Vereinbarung.",
        "einsichtDate": "",
        "einsichtTime": "",
        "einsichtRoom": "",
        "einsichtComment": ""
      }],
    "rooms": [
      "r1006",
      "r1046"
    ],
    "type": "WRITTEN_EXAMINATION_90",
    "material": "alle eigenen",
    "allocation": "MAIN_STUDY",
    "date": 1436862600000
  }
]
```