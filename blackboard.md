# /rest/api/1/blackboard

Type | Mandatory | Param | Input | Default
-----|-----------|-------|-------|---------
Query | No | search | User input text... | none

### Sample Result for /rest/api/1/blackboard

```json
[
    {
        "id": "2anmeldemoeglichkeitfuerlv",
        "author": {
            "id": "nischwitzalfred",
            "name": "Prof. Dr. Nischwitz Alfred"
        },
        "subject": "2. Anmeldemöglichkeit für LV",
        "text": "Für die kommende Lehrveranstaltung, die vom 14.03.-18.3.2016 in Kloster Benediktbeuern stattfinden wird, gibt es noch eine gute Chance, um einen Platz zu erhalten: im Wintersemester 2015/2016 werden 5 Plätze für den Master Wirtschaftsinformatik, 5 Plätze für den Master Informatik, 1 Platz für den Master Stochastic Engineering und 5 Wartelistenplätze für alle Master vergeben. \n.Die Anmeldung erfolgt für die jeweiligen Studiengruppen durch Abgabe des Formulars \"Verbindliche Anmeldung zur LV Soziale Kompetenz\" \nim verschlossenen Kuvert bis spätestens Freitag, 09. Oktober 2015, im Postfach von Prof. Dr. Nischwitz (Link zum Formular: http://w3-o.cs.hm.edu/%7Enischwit/anmeld_soz_komp.pdf)\n.Die Vergabe der Plätze erfolgt im Losverfahren;\n.nicht ausgenutzte Plätze einer Studiengruppe werden den anderen Studiengruppen zugeschlagen;\n.die Verlosung im WS findet am Mittwoch, den 14. Oktober 2015 um 15.15 Uhr im Raum R3.028 statt. Nur wer bei der Verlosung anwesend ist, kann einen Platz erhalten;\n.die Kursleiter behalten sich das Recht vor die Teilnehmerzahl zu ändern;\n.Veranstaltungstermin: 14.03.2016 - 18.03.2016; ganztägig mit Übernachtung;\n.Veranstaltungsort: Kloster Benediktbeuern;\n.Interessenten, die im Oktober 2015 nicht zum Zuge gekommen sind, können sich für die Veranstaltung im März 2017 im Rahmen des beiden Anmeldezeiträume im Mai 2016 und im Oktober 2016 gerne noch einmal um einen Platz bewerben. .\nWeitere Informationen finden Sie über den unten angegebenen Link.\n#Prof. Dr. A. Nischwitz",
        "teachers": [
            {
                "id": "nischwitzalfred",
                "name": "Prof. Dr. Nischwitz Alfred"
            }
        ],
        "groups": [
            {
                "study": "IB",
                "semester": "_7",
                "letter": null
            },
            {
                "study": "IC",
                "semester": "_7",
                "letter": null
            },
            ...
        ],
        "publish": 1441663200000,
        "url": "http://w3-o.cs.hm.edu/~nischwit/Soziale%20Kompetenz.html"
    },
    {
        "id": "abgabenvonbachelorundmasterabschlussarbeiten",
        "author": {
            "id": "dietzhelene",
            "name": " Dietz Helene"
        },
        "subject": "Abgaben von Bachelor- und Masterabschlussarbeiten",
        "text": "*Diese Abgaberegelung gilt für alle Bachelor- und Masterstudiengänge an der Fakultät 07*\n #Abschlussarbeiten können im Sekretariat zu den angegebenen Öffnungszeiten abgegeben werden.\n#\n*Bei Nichtbesetzung des Sekretariats:*\n#\nPersönliche Abgabe: \n#Sie geben die Arbeiten bei dem / der zuständigen Prüfer/Prüferin nach Terminvereinbarung ab.\n#\nAbgabe mit Postversand:\n#Sie senden Ihre Arbeit in der vorgeschriebenen Form an die Fakultät 07, jeweils zu Händen des/der zuständigen Prüfers/Prüferin. Bitte beachten Sie die unterschiedlichen Standorte. Es zählt das Datum des Poststempels als Abgabetermin.",
        "teachers": [],
        "groups": [],
        "publish": 1422572400000,
        "url": ""
    },
    ...
]
```

### Sample Result for /rest/api/1/blackboard?search=system

```json
[
    {
        "id": "verteiltesoftwaresysteme",
        "author": {
            "id": "pleierchristoph",
            "name": "Prof. Dr. Pleier Christoph"
        },
        "subject": "Verteilte Softwaresysteme",
        "text": "Beginn der Vorlesung ist am 01.10.15, Beginn der Praktika gebündelt, damit in der zweiten Woche, TG1 am 08.10.15 und TG2 am 07.10.15. Eine Anmeldung zum Praktikum ist via ZPA erforderlich. Alle Interessierten müssen aus organisatorischen Gründen persönlich zu Beginn von Vorlesung und Praktika anwesend sein, die Teilnahmerechte können ansonsten verfallen.",
        "teachers": [
            {
                "id": "pleierchristoph",
                "name": "Prof. Dr. Pleier Christoph"
            }
        ],
        "groups": [],
        "publish": 1442786400000,
        "url": "http://w3-o.cs.hm.edu/~pleier/lehre.verteilte_systeme.html"
    }
]
```