# /rest/api/job

Type | Params | Input
-----|-------------|---------------------------
Query | id     | Job ID
Query | search | User input text...

> The **contact** field will be replaced by an more specific person object

### Sample Result for /rest/api/job?id=3dsoftwaredeveloperviressimulationstechnologiegmbh

```json
{
    "title": "3D Software Developer",
    "provider": "VIRES Simulationstechnologie GmbH",
    "description": "We are looking for a 3D software developer to support our team in improving our real-time rendering engine.\n\n#*Your Responsibilities*\n.Develop and maintain our rendering engine\n.Research and implement real-time rendering techniques\n.Support customer requests regarding our rendering engine .\n\n\n#*Your Profile*\n.Bachelor’s/Master’s Degree in Computer Science or equivalent\n.Strong knowledge in C++ and OpenGL\n.Experience in OpenSceneGraph is a benefit .\n\n#*Company*\n#VIRES - a products and services company – has its main fields of operation in the automotive\nand railroad industries. In the automotive market, VIRES provides simulation solutions for the\ndevelopment, validation and presentation of driver assistance and active safety systems.\nAdditionally, VIRES is a main contributor and partner in the following standardization projects\nin the automotive industry: OpenDRIVE, OpenCRG and OpenSCENARIO.\nIf you are interested in this work, please send us a short application and we can discuss further steps.\n\n#*Contact*\n#VIRES Simulationstechnologie GmbH\n#Grassinger Straße 8\n#83043 Bad Aibling\n#Phone: +49 8061 / 939093-21\n#e-mail: daniel.wiesenhuetter@vires.com",
    "program": null,
    "contact": {
        "id": "nischwitzalfred",
        "lastName": "Nischwitz",
        "firstName": "Alfred",
        "sex": "MALE",
        "title": "Prof. Dr.",
        "faculty": "_07",
        "status": "PROFESSOR",
        "hidden": true,
        "email": "removed",
        "website": "http://w3-o.cs.hm.edu/~nischwit/",
        "phone": "3742",
        "function": "Competence Center Bildverarbeitung;Labor Computergrafik und Bildverarbeitung;Einsatzplaner Master Informatik;",
        "focus": "Computergrafik; Bildverarbeitung;Mustererkennung",
        "publication": "Ehm, A., Ederer, A., Klein, A., Nischwitz, A. (2015) Adaptive Depth Bias for Soft Shadows, WSCG 2015, Pilsen.\n;\nKlein A., Nischwitz A., Schätz P. und Obermeier P. (2014) Incorporation of thermal shadows into real-time infrared threedimensional image generation. SPIE Optical Engineering Vol. 53(5)-053113, May 2014\n;\nWiesenhütter D., Klein A. und Nischwitz A. (2013)\nLightCluster - Clustering Lights to Accelerate Shadow Computation.\nSiggraph 2013, Anaheim/USA\n;\nWiesenhütter D., Klein A. und Nischwitz A. (2013)\nLightCluster - Clustering Lights to Accelerate Shadow Computation.\nWSCG 2013, Pilsen.\n;\nKlein A., Nischwitz A., Schätz P. und Obermeier P. (2012)\nVerfahren zur Echtzeit-Berechnung von thermischen Schatten in der Infrarot-Bildgenerierung. Patentanmeldung Nr. 10 2012 002 111.9 beim Deutschen Patent- und Markenamt am 06.02.2012.\n;\nKlein A., Tabbert B., Nischwitz A., Obermeier P. (2012)\nVolumetric Percentage Closer Soft Shadows. WSCG 2012, Pilsen.\n;\nKlein A., Nischwitz A., Obermeier P. (2012)\nContact Hardening Soft Shadows using Erosion. WSCG 2012, Pilsen.\n;\nKlein A., Nischwitz A., Schätz P., Obermeier P. (2012)\nREAL-TIME THERMAL SHADOWS. ITBM&S 2012, Ettlingen.\n;\nKlein A., Nischwitz A., Schätz P., Obermeier P. (2012)\nShadows in Infrared Scene Generation. Optro 2012, Paris.\n;\nNischwitz A.(2012) Methode zur Rekonstruktion fehlender Farbwerte in digitalen Kameras (Demosaicing). Patent Nr. 10 2012 002 111.9 beim Deutschen Patent- und Markenamt eingetragen am 06.02.2012.\n;\nNischwitz A., Fischer M., Socher G. und Haberäcker P. (2011) Computergrafik und Bildverarbeitung, 3. verbesserte und erweiterte Auflage. Vieweg+Teubner Verlag, Wiesbaden.\n- Band 1: Computergrafik, 532 Seiten, ISBN 978-3-8348-1304-6.\n- Band 2: Bildverarbeitung, 605 Seiten, ISBN 978-3-8348-1712-9.\n;\nNischwitz A., Lindermeier R. (2010) Was ist gute Lehre und was sind die Voraussetzungen dafür ? Tagungsband zum Forum der Lehre 2010, pp. 11-13, Herausgeber: Waldherr F., Walter C., DiZ - Zentrum für Hochschuldidaktik der bayerischen Fachhochschulen, ISBN 978-3-00-030580-1\n;\nNischwitz A.(2010) Verfahren zur Interpolation von Farbwerten an Bildpunkten eines Bildsensors (Demosaicing). Patent Nr. DE102008063970A1 beim Deutschen Patent- und Markenamt veröffentlicht am 24.06.2010",
        "office": "r3028",
        "emailOptin": true,
        "referenceOptin": true,
        "officeHourWeekday": "WEDNESDAY",
        "officeHourTime": "15:15",
        "officeHourRoom": "",
        "officeHourComment": "Um Anmeldung per Email wird gebeten",
        "einsichtDate": "",
        "einsichtTime": "",
        "einsichtRoom": "r3028",
        "einsichtComment": "Prüfungseinsicht: 09.15 - 10.00 Uhr. Um Anmeldung per Email zur Prüfungseinsicht wird gebeten."
    },
    "expire": 1446159600000,
    "url": "http://www.vires.com",
    "id": "3dsoftwaredeveloperviressimulationstechnologiegmbh"
}
```

### Sample Result for /rest/api/job?search=Bachelor

```json
[
   {
      "title":"Abschlussarbeit: Deployment and Release of an Open Source Software",
      "provider":"VIRES Simulationstechnologie GmbH",
      "description":"*Bachelor's Thesis*\n#Within the scope of this thesis, the student shall deploy and release the source of an already\ndeveloped software for validating the file format OpenDRIVE (opendrive.org). This includes\nthe definition of validation rules for OpenDRIVE, the testing of the software for different\nstandards of OpenDRIVE, the clearification of the licensing and any other task for the proper\ndeployment and release of the software.\nIt is also possible to finish this work during an internship.\n\n#*Master's Thesis*\n#In addition to the above mentioned work, the software shall be analyzed for refactoring and\nthe implementation of missing features. This could include a preview visualization of the road\nnetwork defined by OpenDRIVE, for example.\nIt is also possible to finish this work as a student trainee within one year.\n\n\n#*Your Profile*\n.Student of Information Systems and Management or Computer Science\n.Intermediate knowledge in Java\n.Experience with Apache Maven is a benefit .\n\n#*Company*\n#VIRES - a products and services company – has its main fields of operation in the automotive\nand railroad industries. In the automotive market, VIRES provides simulation solutions for the\ndevelopment, validation and presentation of driver assistance and active safety systems.\nAdditionally, VIRES is a main contributor and partner in the following standardization projects\nin the automotive industry: OpenDRIVE, OpenCRG and OpenSCENARIO.\nIf you are interested in this work, please send us a short application and we can discuss\nfurther steps.\n\n#*Contact*\n#VIRES Simulationstechnologie GmbH\n#Grassinger Straße 8\n#83043 Bad Aibling\n#Phone: +49 8061 / 939093-21\n#e-mail: daniel.wiesenhuetter@vires.com",
      "program":null,
      "contact":"nischwitzalfred",
      "expire":1439244000000,
      "url":"http://www.vires.com",
      "id":"abschlussarbeitdeploymentandreleaseofanopensourcesoftwareviressimulationstechnologiegmbh"
   },
   {
      "title":"Abschlussarbeit: IMPLEMENTIERUNG EINES TRACKERS AUF EINEM XILINX ZYNQ-BOARD",
      "provider":"MBDA Deutschland GmbH",
      "description":"Als High-Tech-Unternehmen der Verteidigungsindustrie entwickeln, produ­zieren und warten wir Lenk­flug­körper­systeme, Komponenten und Subsysteme für Luftwaffe, Marine und Heer. Wir suchen engagierte und motivierte Studentinnen und Studenten, die mit uns an der Sicherheit der Zukunft arbeiten. Als Absolvent (m/w) bieten wir Ihnen die Chance, Ihre Abschlussarbeit (Bachelor, Master oder Diplom) bei uns anzufertigen. \n\n#*Ihr Thema:*\n.Implementierung eines modernen Tracking-Algorithmus auf einem Xilinx Zynq-Board\n.Einarbeitung in die Algorithmik des Kernelized Correlation Trackers\n.Einweisung in ein High-Level-Synthese-Tool wie z.B. Vivado HLS\n.Test des Trackers und Dokumentation der Arbeit .\n\nBei der MBDA Deutschland GmbH existiert eine Implementierung eines Kernelized Correlation Trackers auf einem Smartphone: D.h. eines lernfähigen Trackers, der bei jedem neuen Bild neben der Zieldetektion auch einen Lernschritt zur Unterscheidung zwischen Ziel und Hintergrund durchführt. Der Tracker läuft auf den neuesten Smartphones sehr performant, was durch eine optimale Ausnutzung der Hardware möglich ist. Die Berechnung der Merkmalsvektoren findet unter OpenCL auf der Grafikkarte (GPU) statt und die FFTs (Fast Fourier Transform) werden mit ARM-NEON-Features durchgeführt. Ziel der Arbeit ist es, diesen modernen Tracking-Algorithmus auf einem Xilinx Zynq-Board zu implementieren, um einerseits Echtzeitfähigkeit zu erlangen (50 FPS) und andererseits eine Hardware zu benutzen, die für kommerzielle Zwecke qualifizierbar ist. Dafür arbeiten Sie sich zunächst in die Algorithmik des Kernelized Correlation Trackers sowie in die Entwicklungsumgebung des Xilinx Zynq-Boards ein. Darüber hinaus erhalten Sie eine Einweisung in ein High-Level-Synthese-Tool, wie z.B. Vivado HLS. Diese Algorithmen implementieren Sie anschließend auf dem Xilinx Zynq-Board unter Ausnutzung der verfügbaren Hardware (Multicore-ARM-CPU und FPGA). Durch einen geeigneten Test des Trackers und die Dokumentation schließen Sie Ihre Arbeit ab.\n\n\n#*Unsere Erwartung:*\n.Immatrikulation in einem Master- oder Diplomstudiengang der Fachrichtungen Elektrotechnik oder Informatik\n.Gute Kenntnisse in der Programmierung mit C++, Java und Matlab/Simulink\n.Gute Kenntnisse in der FPGA-Programmierung, VHDL oder Verilog .\n\n#*Unser Angebot:*\n.Anspruchsvolle und reale Themen aus der Forschung und Entwicklung\n.Überdurchschnittliche Vergütung und attraktive Zusatzleistungen\n.Persönliche und fachliche Betreuung der Studien- bzw. Abschlussarbeit .\n\n\n\n#*Ihre Bewerbung:*\n#Wir freuen uns auf die Zusendung Ihrer Bewerbungsunterlagen (Moti­vations­schreiben, Lebenslauf, aktuelle Noten-/Leistungsübersicht sowie Imm­atri­ku­la­tions­be­schei­nigung) unter Angabe der Stellenkennziffer SOB/OPE2-F3/15/543 vorzugsweise per E-Mail an bewerbung@mbda-careers.de\n#MBDA Deutschland GmbH\n#Recruiting\n#Hagenauer Forst 27\n#86529 Schrobenhausen\n#Phone: +49 8252 990",
      "program":null,
      "contact":"nischwitzalfred",
      "expire":1442008800000,
      "url":"http://www.mbda-careers.de",
      "id":"abschlussarbeitimplementierungeinestrackersaufeinemxilinxzynqboardmbdadeutschlandgmbh"
   },
   {
      "title":"Abschlussarbeit: Integration of Geometry Instancing to an OpenSceneGraph App",
      "provider":"VIRES Simulationstechnologie GmbH",
      "description":"*Bachelor's Thesis*\n#Whitin the scope of this thesis, the student shall implement and integrate Geometry\nInstancing to the VIRES ImageGenerator, which is a rendering engine based on\nOpenSceneGraph. This inlcudes the preperation of the user generated virtual world for the\nvisualization of trees, grass, buildings and any other objects in real time.\nIt is also possible to finish this work during an internship.\n\n#*Master's Thesis*\n#In addition to the above mentioned implementation, the student shall extend the approach by\nvariations. This includes modifcations in size, color or even materials and textures. A method\nfor the procedural generation of the world can be discussed as well.\nIt is also possible to finish this work as a student trainee within one year.\n\n#*Your Profile*\n.Student of Computer Science or comparable engineering programs\n.Strong knowledge in C++ and OpenGL\n.Experience in OpenSceneGraph is a benefit .\n\n#*Company*\n#VIRES - a products and services company – has its main fields of operation in the automotive\nand railroad industries. In the automotive market, VIRES provides simulation solutions for the\ndevelopment, validation and presentation of driver assistance and active safety systems.\nAdditionally, VIRES is a main contributor and partner in the following standardization projects\nin the automotive industry: OpenDRIVE, OpenCRG and OpenSCENARIO.\nIf you are interested in this work, please send us a short application and we can discuss\nfurther steps.\n\n#*Contact*\n#VIRES Simulationstechnologie GmbH\n#Grassinger Straße 8\n#83043 Bad Aibling\n#Phone: +49 8061 / 939093-21\n#e-mail: daniel.wiesenhuetter@vires.com",
      "program":null,
      "contact":"nischwitzalfred",
      "expire":1439244000000,
      "url":"http://www.vires.com",
      "id":"abschlussarbeitintegrationofgeometryinstancingtoanopenscenegraphappviressimulationstechnologiegmbh"
   },
   {
      "title":"Abschlussarbeit: Prototype Implementation of an Ultrasonic Sensor",
      "provider":"VIRES Simulationstechnologie GmbH",
      "description":"*Bachelor's Thesis*\n#Within the scope of this thesis, the student shall analyse publicly available characteristics of\nultrasonic sensors which are usually found in parking assistance systems in automotive\napplications. A model that can be realized by means of a real-time ray-tracer shall be derived\nfrom the analysis. The model shall include a set of materials with relevant properties for the\nuse case. A prototype implementation shall be performed using the tool-chain VIRES toolchain\nVirtual Test Drive (VTD).\nIt is also possible to perform this work during an internship.\n\n#*Master's Thesis*\n#In addition to the above mentioned task, the model shall be validated using reference\nobjects / materials and publicly available reference data. The material classification of\ncomplex objects (e.g. vehicles, pedestrians) shall be analyzed and implemented.\nIt is also possible to perform this work as a student trainee within one year.\n\n#*Your Profile*\n.Student of Computer Science or comparable engineering programs\n.Strong knowledge in C++\n.Experience in OpenSceneGraph and Nvidia OptiX is a benefit .\n\n#*Company*\n#VIRES - a products and services company – has its main fields of operation in the automotive\nand railroad industries. In the automotive market, VIRES provides simulation solutions for the\ndevelopment, validation and presentation of driver assistance and active safety systems.\nAdditionally, VIRES is a main contributor and partner in the following standardization projects\nin the automotive industry: OpenDRIVE, OpenCRG and OpenSCENARIO.\nIf you are interested in this work, please send us a short application and we can discuss\nfurther steps.\n\n#*Contact*\n#VIRES Simulationstechnologie GmbH\n#Grassinger Straße 8\n#83043 Bad Aibling\n#Phone: +49 8061 / 939093-21\n#e-mail: daniel.wiesenhuetter@vires.com",
      "program":null,
      "contact":"nischwitzalfred",
      "expire":1439244000000,
      "url":"http://www.vires.com",
      "id":"abschlussarbeitprototypeimplementationofanultrasonicsensorviressimulationstechnologiegmbh"
   },
   {
      "title":"Abschlussarbeit: Road Generation from OpenDRIVE in OpenSceneGraph",
      "provider":"VIRES Simulationstechnologie GmbH",
      "description":"*Bachelor's Thesis*\n#Within the scope of this thesis, the student shall implement a method for generating a user\ndefined road from the open file format OpenDRIVE (opendrive.org) in an OpenSceneGraph\nexample application. OpenDRIVE logically defines a road network through lines, circles,\nclothoids, splines and other definitions. This information should be used to generate 3D\nmeshes for rendering roads in real time.\nIt is also possible to finish this work during an internship.\n\n#*Master's Thesis*\n#In addition to the above mentioned OpenSceneGraph example application, the approach\nshall be integrated to the VIRES tool-chain Virtual Test Drive (VTD). This includes the porting\nto the world generation tool RoadDesigner for the generation of the road.\nIt is also possible to finish this work as a student trainee within one year.\n\n#*Your Profile*\n.Student of Computer Science or comparable engineering programs\n.Strong knowledge in C++ and OpenGL\n.Experience in OpenSceneGraph is a benefit .\n\n#*Company*\n#VIRES - a products and services company – has its main fields of operation in the automotive\nand railroad industries. In the automotive market, VIRES provides simulation solutions for the\ndevelopment, validation and presentation of driver assistance and active safety systems.\nAdditionally, VIRES is a main contributor and partner in the following standardization projects\nin the automotive industry: OpenDRIVE, OpenCRG and OpenSCENARIO.\nIf you are interested in this work, please send us a short application and we can discuss\nfurther steps.\n\n#*Contact*\n#VIRES Simulationstechnologie GmbH\n#Grassinger Straße 8\n#83043 Bad Aibling\n#Phone: +49 8061 / 939093-21\n#e-mail: daniel.wiesenhuetter@vires.com",
      "program":null,
      "contact":"nischwitzalfred",
      "expire":1439244000000,
      "url":"http://www.vires.com",
      "id":"abschlussarbeitroadgenerationfromopendriveinopenscenegraphviressimulationstechnologiegmbh"
   },
   {
      "title":"Abschlussarbeit: Scenes with a large Number of Lights in OpenSceneGraph",
      "provider":"VIRES Simulationstechnologie GmbH",
      "description":"*Bachelor's Thesis*\n#Within the scope of this thesis, the student shall implement a method for rendering a large\nnumber of lights in an OpenSceneGraph example application. The approach should support\nserveral hundred lights in real time, which could be either static or dynamic (light properties\nand attitude) point and spot light sources.\nIt is also possible to finish this work during an internship.\n\n#*Master's Thesis*\n#In addition to the above mentioned OpenSceneGraph example application, the approach\nshall be integrated to the VIRES tool-chain Virtual Test Drive (VTD). This includes the porting\nto the rendering engine VIRES ImageGenerator and the placement of static light sources in\nthe user generated virtual world. The defintion of more complex light sources can be\ndiscussed as well.\nIt is also possible to finish this work as a student trainee within one year.\n\n\n#*Your Profile*\n.Student of Computer Science or comparable engineering programs\n.Strong knowledge in C++ and OpenGL\n.Experience in OpenSceneGraph is a benefit .\n\n#*Company*\n#VIRES - a products and services company – has its main fields of operation in the automotive\nand railroad industries. In the automotive market, VIRES provides simulation solutions for the\ndevelopment, validation and presentation of driver assistance and active safety systems.\nAdditionally, VIRES is a main contributor and partner in the following standardization projects\nin the automotive industry: OpenDRIVE, OpenCRG and OpenSCENARIO.\nIf you are interested in this work, please send us a short application and we can discuss\nfurther steps.\n\n#*Contact*\n#VIRES Simulationstechnologie GmbH\n#Grassinger Straße 8\n#83043 Bad Aibling\n#Phone: +49 8061 / 939093-21\n#e-mail: daniel.wiesenhuetter@vires.com",
      "program":null,
      "contact":"nischwitzalfred",
      "expire":1439244000000,
      "url":"http://www.vires.com",
      "id":"abschlussarbeitsceneswithalargenumberoflightsinopenscenegraphviressimulationstechnologiegmbh"
   },
   {
      "title":"Abschlussarbeit: Special Effects with Particle Systems in OpenSceneGraph",
      "provider":"VIRES Simulationstechnologie GmbH",
      "description":"*Bachelor's Thesis*\n#Within the scope of this thesis, the student shall implement several special effects with\nparticle systems in an OpenSceneGraph example application. Possible effects could handle\nthe interaction of objects with rain, snow or dust in real time. This includes spray from roads,\nsmear effects on wind shields or any other potential effect. The scope of the work can be\ndiscussed.\nIt is also possible to finish this work during an internship.\n\n#*Master's Thesis*\n#In addition to the above mentioned OpenSceneGraph example application, the approach\nshall be integrated to the VIRES tool-chain Virtual Test Drive (VTD). This includes the porting\nto the VIRES ImageGenerator and an integration to an OptiX based rendering engine.\nIt is also possible to finish this work as a student trainee within one year.\n\n#*Your Profile*\n.Student of Computer Science or comparable engineering programs\n.Strong knowledge in C++ and OpenGL\n.Experience in OpenSceneGraph is a benefit .\n\n#*Company*\n#VIRES - a products and services company – has its main fields of operation in the automotive\nand railroad industries. In the automotive market, VIRES provides simulation solutions for the\ndevelopment, validation and presentation of driver assistance and active safety systems.\nAdditionally, VIRES is a main contributor and partner in the following standardization projects\nin the automotive industry: OpenDRIVE, OpenCRG and OpenSCENARIO.\nIf you are interested in this work, please send us a short application and we can discuss\nfurther steps.\n\n#*Contact*\n#VIRES Simulationstechnologie GmbH\n#Grassinger Straße 8\n#83043 Bad Aibling\n#Phone: +49 8061 / 939093-21\n#e-mail: daniel.wiesenhuetter@vires.com",
      "program":null,
      "contact":"nischwitzalfred",
      "expire":1439244000000,
      "url":"http://www.vires.com",
      "id":"abschlussarbeitspecialeffectswithparticlesystemsinopenscenegraphviressimulationstechnologiegmbh"
   },
   {
      "title":"Abschlussarbeit: Terrain Generation and Rendering in OpenSceneGraph",
      "provider":"VIRES Simulationstechnologie GmbH",
      "description":"*Bachelor's Thesis*\n#Within the scope of this thesis, the student shall implement a method for generating and\nrendering a user defined 3D terrain in an OpenSceneGraph example application. It is\npossible to divide the approach into two steps. First, the terrain can be defined with given\nrequirements for saving it to an exchangable file format. Second, the file is loaded for\nrendering the terrain in real time. The main requirement for the terrain will be the combination\nwith a given road network.\nIt is also possible to finish this work during an internship.\n\n#*Master's Thesis*\n#In addition to the above mentioned OpenSceneGraph example application, the approach\nshall be integrated to the VIRES tool-chain Virtual Test Drive (VTD). This includes the porting\nto the rendering engine VIRES ImageGenerator for the visualization and the world generation\ntool RoadDesigner for the generation of the terrain.\nIt is also possible to finish this work as a student trainee within one year.\n\n#*Your Profile*\n.Student of Computer Science or comparable engineering programs\n.Strong knowledge in C++ and OpenGL\n.Experience in OpenSceneGraph is a benefit .\n\n#*Company*\n#VIRES - a products and services company – has its main fields of operation in the automotive\nand railroad industries. In the automotive market, VIRES provides simulation solutions for the\ndevelopment, validation and presentation of driver assistance and active safety systems.\nAdditionally, VIRES is a main contributor and partner in the following standardization projects\nin the automotive industry: OpenDRIVE, OpenCRG and OpenSCENARIO.\nIf you are interested in this work, please send us a short application and we can discuss\nfurther steps.\n\n#*Contact*\n#VIRES Simulationstechnologie GmbH\n#Grassinger Straße 8\n#83043 Bad Aibling\n#Phone: +49 8061 / 939093-21\n#e-mail: daniel.wiesenhuetter@vires.com",
      "program":null,
      "contact":"nischwitzalfred",
      "expire":1439244000000,
      "url":"http://www.vires.com",
      "id":"abschlussarbeitterraingenerationandrenderinginopenscenegraphviressimulationstechnologiegmbh"
   },
   {
      "title":"Umfrage zur Arbeitgeberattraktivität - Amazon-Gutscheine zu gewinnen",
      "provider":"Personal der Polizei und des Landesamts für Verfassungsschutz, Aus- und Fortbildung",
      "description":"Liebe Studierende,\n\n#im Rahmen meiner Masterarbeit (\"Gewinnung von Fachkräften für den IT-Bereich der Bayer. Polizei - eine Studie zur Arbeitgeberattraktivität aus Studierendensicht\") führe ich an der Hochschule für öffentliche Verwaltung Kehl eine Umfrage zum Thema „Arbeitgeberattraktivität“ durch. Zielgruppe sind Studierende im Studiengang Informatik, mit dem (vorläufigen) Ziel mit dem akad. Grad „Bachelor“ abzuschließen.\n \n#Bitte nehmen Sie sich ca. 10 Minuten Zeit, um an der anonymen Umfrage teilzunehmen. Sie ermöglichen mir dadurch Ihre Anforderungen an einen künftigen Arbeitgeber besser einschätzen zu lernen. \n.\nEine Weitergabe oder Verarbeitung der Daten an Dritte erfolgt nicht.\n.\nUnter allen Teilnehmern wird werden Amazon-Gutscheine im Gesamtwert von 175,00 € verlost. Diese verteilen sich wie folgt:\n\n1. Preis: 100,00 €\n2. Preis: 50,00 €\n3. Preis: 25,00 €\n\nVielen Dank für Ihre Teilnahme!\n\nBei Rückfragen stehe ich gerne zur Verfügung!\n\nMit freundlichen Grüßen\n\nPhilipp Fay",
      "program":"IB",
      "contact":"dietzhelene",
      "expire":1438293600000,
      "url":"https://spss-fhvr.bayern.de/mrIWeb/mrIWeb.dll?I.Project=IC3V1",
      "id":"umfragezurarbeitgeberattraktivitaetamazongutscheinezugewinnenpersonalderpolizeiunddeslandesamtsfuerverfassungsschutzausundfortbildung"
   }
]
```