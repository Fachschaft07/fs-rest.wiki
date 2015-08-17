## 2015-08-17
Raumsuche:
Hin: Wochentag (z.B. mo) Uhrzeit (z.B. 08:15)
Zurück: 
```json
[
	{
		"name": R2.018,
		"hour": 13,
		"minute" 30
	},
	{
		....
	}
]
```

TODO:
	- Uhrzeit flexibel
	
========================================================================


Job:
	Hin: Nix
	Zurück: 
```json
	[
		{
			"title": "3D Software Developer",
			"provider": "Vires",
			"description": 	"asdfasdfasdfasdfasdf"
			"contact": 	{
							"id": "nischwitzalfred",
							"lastName": "Nischwitz",
							"firstName": "Alfred",
							"title": "Prof. Dr."
						}
		},
		{
			...
		}
	]
```
TODO:
	- Format in description ändern
	
========================================================================

MVV:
	Hin: PASING oder LOTHSTR
	Zurück: 
```json
	[
		{
			"line":"22"
			"destination":"Karlsplatz (Stachus)",
			"depature":1436283180000
		},
		{
			....
		}
	]
```

TODO:
	- DONE

========================================================================

Modul Katalog: 
	Hin: id
	
	Zurück:
```json
	{
		"name": "Betriebssysteme II",
		"credits": 5,
		"sws": 4,
		"responsible": {
							"id": "nischwitzalfred",
							"lastName": "Nischwitz",
							"firstName": "Alfred",
							"title": "Prof. Dr."
							}
		"teachers": [
						{
							"id": "nischwitzalfred",
							"lastName": "Nischwitz",
							"firstName": "Alfred",
							"title": "Prof. Dr."
						},
						{
							....
						}
					],
		"languages": ["en", "de", ... ],
		"form": "LECTORS_PLACEMENT",
		"effort": "28 h vor, ...",
		"prerequirements": "Kenntnisse analog Betriebssysteme I",
		"goals": "Vertiefte Kenntnis spezieller...",
		"content": "Es werden spezielle.....",
		"literatur": "Titel der Bücher...",
		"modulecodes": 	[
							{
								"offer": "SINGLE",
								"examType": "ORAL_EXAMINATION",
								"semester": [6,7],
								"curriculum": "Fach der Wahlpflicht...."
							},
							{
								....
							}
						] 
	}
```
	
TODO: Feld id hinzufügen (AUCH AUF GITHUB)

========================================================================

News:
	Hin: nix
	Zurück:
```json
	[
		{
			"title": "hansdampf",
			"content": "bananaphone",
			"date": wann reingestellt,
			"image": "url"
		},
		{
			....
		}
	]
```
	
========================================================================

Schwarzes Brett:
	Hin: nix
	Zurück:
```json
	[
		{
			"id": "abgabevonbachelorarbeiten",
			"author":	{
							"id": "nischwitzalfred",
							"lastName": "Nischwitz",
							"firstName": "Alfred",
							"title": "Prof. Dr."
						},
			"subject": "Abgabe von Bachelorarbeiten",
			"text": "text als String bitte format in die tonne kloppen",
			"teachers": [
							{
								"id": "nischwitzalfred",
								"lastName": "Nischwitz",
								"firstName": "Alfred",
								"title": "Prof. Dr."
							},
							{
								....
							}
						],
			"groups": 	[
							{
								"semester": 5,
								"letter": "A",
								"study": "IF"
							},
							{	
								...
							}
						],
			"publish": timestamp,
			"url": "url als String"
		},
		{
			....
		}
	]
```

TODO: Serialisieren

========================================================================

Mensa:
	Hin: MENSA_LOTHSTRASSE
	Zurück:
```json
	[
		{
			"date": timestamp,
			"type": "MEAT",
			"name": "Kaisersemmel mit weißer Bratwurst",
			"additives":["BEEF", "PIG", "PHOSPHATE"]
		},
		{
			....
		}
	]
```
TODO:
	- Fehlermeldung in Ferien
	
========================================================================
	
Stundenplan:
	Erstellen:
		Hin: Studiengruppe (if1a)
		Zurück: 
```json
		[
			{
				"moduleID": "irgendwieID",
				"moduleName": "Betriebssysteme 1",
				"teacher": {
								"id": "nischwitzalfred",
								"lastName": "Nischwitz",
								"firstName": "Alfred",
								"title": "Prof. Dr.",
							}
				"groups": [1,2,3....]
			},
			{
				....
			}
		]
```
	
	Speichern:
	Hin: moduleID, teacherID, PK-Gruppe
	Zurück:
```json
		[
			{
				"day": "MONDAY",
				"hour" : 13,
				"minute": 30,
				"room": "r1007,
				"suffix": "Praktikum 3. Teilgruppe 14-Täglich",
				"moduleName": "Technische Informatik I",
				"teacher": {
								"id": "nischwitzalfred",
								"lastName": "Nischwitz",
								"firstName": "Alfred",
								"title": "Prof. Dr.",
							}
			},
			{
				....
			}
		]
```


========================================================================

Lost&Found:

	Hin: nix
	Zurück:
```json
		[
			{
				"subject": "USB-Stick mit RSA ScureID",
				"date": Timestamp
			},
			{
				...
			}
		]
```

========================================================================

FS-Presence:
	Hin: nix
	Zurück:
```json
		[
			{
				"name": "Fabio",
				"state": "busy"
			},
			{
				...
			}
		]
```