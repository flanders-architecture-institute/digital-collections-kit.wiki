# Goed om te weten voor het reproduceren
De algemene standaarden om goede reproducties te maken staan beschreven op de website CEST. Om te reproduceren met voldoende achtergrondkennis is het een goed idee om deze eerst door te nemen: https://www.projectcest.be/wiki/Richtlijnen
Neem ook deze pagina op TRACKS door: https://www.projecttracks.be/overzicht-toolbox/digitaliseren/kwaliteitsvol-digitaliseren-van-tekst-en-beeldmateriaal

Verklarende woordenlijst:
* Master/archiefkopie = de reproductie zoals die uit de scanner of het fototoestel komt. De master bewaren wij als archiefkopie.
* Reproductiekopie = het bestand van de hoogste kwaliteit dat resulteert na beeldbewerkingen op de master (bv. een beeld dat is rechtgezet, randen die zijn bijgesneden enz.)
* Raadpleegkopie = Een licht bestand, gecomprimeerd, voor publicatie op het web

# Scope van digitaliseren
Het VAi digitaliseert in eerste instantie met een focus op het behoud van de informatie op de archiefdocumenten. De digitalisering is standaard niet objectgericht. We focussen ons bv. niet op de materiële staat van een object. Daarom kiezen we voor de meeste archiefdocumenten (vanaf A4) voor een resolutie van 300 ppi op ware grootte. Hier kan uitzonderlijk van afgeweken worden indien er goede argumenten voor zijn. In functie van tentoonstellingen kan het bv. nodig zijn om archiefdocumenten vele malen uit te vergroten, wat een hogere resolutie kan vereisen.

# De modelflow

![Modelflow](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/modelflow_digitize_A3.png)

## 1) Selectie van materiaal
Selecteer het digitaal materiaal in samenspraak met de collega's. Leg zoveel mogelijk op voorhand de datum vast waarop je de scanner wilt gebruiken en plan dit in met de digitaliseringsverantwoordelijke. Doe dit bv. op de collectiestaf.

## 2) Basisregistratie
Iedere reproductie in onze digitale collectie moeten we eenduidig kunnen terugbrengen tot het origineel.
* Digitaliseer je één document of object uit een archiefgeheel, zorg dan dat je altijd een objectnummer toevoegt aan het origineel en dat je dit als object registreert in ABS.
* Digitaliseer je een volledig archiefgeheel (een archief, reeks, of bestanddeel), dan volstaat het dat het archiefgeheel als archief is geregistreerd in het ABS.

Het objectnummer en de referentiecode van het archiefgeheel worden gebruikt in de bestandsnamen.

**Meer info over de objectnummers**

* Het objectnummer is de __onverbreekbare link__ tussen Archiefbeheersysteem (ABS) en object.
* __Elk objectnummer moet uniek zijn!__ ... over de hele collectie!
* Alle objectnummers volgen hetzelfde sjabloon met zeven cijfers: b. obj-0002355
	* Bij foto’s: breng dit met potlood aan op de achterkant van de foto
	* Bij tekeningen: breng dit met potlood aan op een papieren zuurvrije omslag
* Om uniciteit te verzekeren heeft iedere werknemer zijn eigen set aan objectnummers. Vraag deze set aan voor je begint te beschrijven. (Zie `Collectiebeheer/08_objectbeheer` op Sharepoint)


## 3) Minimaal beschrijven
### Objecten
Volgende velden moeten bij __objecten_ _voor het digitaliseren ALTIJD ingevuld worden in het ABS:
* Objectnummer (= basisregistratie)
* Objectnaam (= basisregistratie)
* Titel (= basisregistratie)
* Archief of collectie (= basisregistratie)
* Container ID (= basisregistratie)
* Afmetingen
* Conditiescore

Volgende velden worden bij voorkeur ingevuld INDIEN de info meteen afleidbaar is uit het stuk:
* Vervaardiger

Heb je weinig tijd, bouw de titel op als volgt: `<Objectnaam>, ref. <objectnummer>`

Heb je voldoende tijd, bouw de titel op als volgt:
`[Objectnaam] van/over/met... [onderwerp] van/ in het kader van/ ... [object/gebouw/infrastructuur/evenement] te [locatie] door [De maker van het object] (straatnaam huisnummer)`

### Archieven

Volgende velden voor het archiefbestanddeel moeten voor het digitaliseren ALTIJD ingevuld worden in het ABS:
* Referentienummer
* Titel
* Beschrijvingsniveau
* Bovenliggend niveau
* Topniveau
* (Bij voorkeur) Container ID

Normaal vul je al deze velden in tijdens basisregistratie.

Bouw de titel voor projectdossiers op als volgt:
`Projectdossier van/over/met... [onderwerp] van/ in het kader van/ ... [object/gebouw/infrastructuur/evenement] te [locatie], [Land-indien-niet-België] ([straatnaam huisnummer])`

Bouw de titel voor andere soorten bestanddelen op als volgt:
`[Redactionele vorm] van/over/met... [korte inhoudsomschrijving]`

**Verzorg je titels!** Ze zijn samen met het referentienummer het belangrijkste veld. Zie voor meer details onze handleiding

## 4) Digitaliseren
Gebruik voor het digitaliseren de algemene Maccomputer. Deze heeft alle nodige programma's voor een goed digitaliseringsproces met de meest recente updates.

### 4.1) Vooraf
* Reinig de plaat van de scanner zo proper mogelijk
* Zorg dat je geen scherpe voorwerpen zoals ringen of andere sieraden aan je handen hebt om de scanplaat te beschermen
* Reinig het origineel document zo proper mogelijk
* Creëer een tijdelijke folder op de Mac waar je de bestanden opslaat. (__Opgelet!__ Zolang je bestanden enkel op de directory staan, worden deze niet gebackupt! Na het einde van je scanbeurt moeten deze worden verplaatst naar de verwerkingsschijf)
* Creëer een folder op de NAS-server in de folder `\DIGITIZE`. Vraag dit best aan de digitaliseringsverantwoordelijke, zodat de folder juist wordt geplaatst en benoemd. Op het einde van de dag, na je scanbeurt, plaats je de resultaten hiernaar over.
* Zie voor het digitaliseren de uitgebreidere uitleg per scanner onder

### 4.2) Bestandsnaam scan
De bestandsnamen van de scans bevatten het objectnummer, het archiefnummer, een oplopend nummer (voor bijvoorbeeld voor- of achterkant van een foto, of meerdere pagina's in een boek), de aanduiding M of B en de extensie van de scan.

Algemene info over[regels voor bestandsnaamgeving in het VAi](https://github.com/flanders-architecture-institute/digital-collections-kit/wiki/Digitaliseren---Codes-voor-bestandsnamen).

Voor de duidelijkheid: De bestanden die je maakt tijdens het digitaliseren krijgen __ALTIJD__ de aanduiding "M" mee!!

### 4.3) Scannen met de Epson Expression 12000XL (tot A3)

!! Vraag aan de scanoperator van het VAi om de scan te maken. Hij/zij werkt met een gecontroleerde flow waarmee we een zo waarheidsgetrouw mogelijke reproductie kunnen maken. De scanoperator werkt ook met de correcte voorinstellingen.

We gebruiken de Silverfast software. Gebruik geen andere software, die heeft niet dezelfde kwaliteit. Zorg ervoor dat volgende instellingen correct zijn ingesteld (Voor Silverfast versie 8.8):
* Auto Sharpening: Nee (Geef softwarematige verbeteringen!)
* Internal colour profile: eciRGBv2 (Als dit niet correct is, zal de kleur niet correct worden opgeslagen)
* Embed colour profile: Ja
* Bestandsformaat: TIFF
* Compressie: Nee (Geen compressie in de tiffs!)
* Autofocus: Ja
* Sample rate (resolutie): Minstens 300 ppi, maximaal 600 ppi (vanaf documenten kleiner dan A5)
* Bitdiepte: 48 --> 24. 48 bij originelen met hoog dynamisch bereik, zoals dia's, foto's...
* Schakel onder 'Special' de functie HiRePP® uit. (Doe je dit niet, dan krijg je multipage TIFFs) Meer info: https://forum.silverfast.com/about-silverfast-f1/silverfast-exporting-multi-page-tiff-t6438.html

Andere afspraken:
* Zorg dat je minstens een rand van een halve centimeter rond het document neemt. Op die manier hebben we steeds een bewijs dat het document in zijn volledigheid ingescand werd.
* Voor transparante documenten of calques gebruik je een witte achtergrond (standaard het geval bij de Epson Expression 12000XL)
* Als je enkel bepaalde zones van het scanoppervlak wilt scannen, selecteer deze dan.

!! Scans die we maken met andere scansoftware zijn niet geschikt voor duurzaam gebruik. De gratis te downloaden software voor Epson laat bv. niet toe om het kleurprofiel te kiezen.

### 4.4) Scannen met de SMA scanner (tot A0)
To do

## 5) Post processing
Tijdens het post processen (nabewerken) maak je de reproductiekopie op basis van de master die uit je scanner komt. Nabewerken kan beeld per beeld in Photoshop. Je kunt ook meerdere beelden tegelijk (in batch) bewerken door gebruik te maken van Bridge. Deze handleiding gaat verder in op het gebruik van Bridge.:

1. Maak eerst een kopie van je masterbestanden. Klik op "Bewerken" en vervolgens "Dupliceren".
1. Wijzig de naam van de bestanden van "M" naar "B". Dit doe je door alle gedupliceerde bestanden te selecteren, te klikken op "Extra" en vervolgens "Naam wijzigen in batch")
1. Doe de nodige bewerkingen op de B-bestanden. Tijdens de post processing doen we enkel roteren en bijsnijden:
	1. Roteren of rechtzetten. Probeer roteren zoveel mogelijk te vermijden door het origineel zo recht mogelijk in te scannen.
	1. Bijsnijden, croppen of kadreren. Op de reproductiekopie kunnen de randen volledig worden bijgesneden, zodat een mooi beeld ontstaat dat geschikt is voor website- of boekpublicatie.
1. Sla de bewerkte reproductiekopie op. Sla __NOOIT__ op met compressie, ook niet als die lossless is!!
1. Meer gespecialiseerde beeldbewerking wordt enkel gedaan door onze digitaliseringsverantwoordelijke.

Uit tests blijkt Bridge veel geheugen in te nemen. Zorg **altijd** dat je met een internetkabel bent geconnecteerd met de NAS, zodat beelden niet via de WIFI moeten worden aangesproken. (Wanneer de beelden die je bewerkt op de NAS staan)

Weetjes: naast Bridge kun je ook gebruik maken van Imagemagick om bestanden van TIFF te converteren naar JPEG. Gebruik dit enkel als je weet wat je doet. Zie https://github.com/flanders-architecture-institute/digital-collections-kit/wiki/Working-with-Imagemagick

Het kan handig zijn om grote hoeveelheden jpegs af te zonderen voor raadplegingsdoeleinden. Dit kan met een Robocopy script: https://github.com/flanders-architecture-institute/digital-collections-kit/wiki/Working-with-robocopy

## 6) Naar collectieschijf
Om alles vlot te laten verlopen is het aan te raden om de scans tijdens het werk op te slaan in een tijdelijke folder op de Mac. Ook het nabewerken gebeurt best in diezelfde folder op de Mac. Het is wel belangrijk dat je een dag werk steeds opslaat in de verwerkingsruimte op de NAS server, in de folder `\DIGITIZE`. Eenmaal op de NAS zorgt de digitaliseringsverantwoordelijke voor:
* Controle van scankwaliteit, volledigheid en bestandsnaamgeving
* Het creëren van de raadpleegkopieën in JPEG (Compressie 1:10)
* Meer gespecialiseerde bestandsbewerkingen

Na controles en bewerkingen plaatst de digitaliseringverantwoordelijke de voltooide reproducties op de collectieschijf. Zie hiervoor: https://github.com/flanders-architecture-institute/digital-collections-kit-private/blob/main/QNAP_info.md