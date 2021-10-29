# Scope van de handleiding
Deze handleiding is van toepassing op:
* Digitaliseren van geselecteerd materiaal uit archieven (enkelvoudige tekeningen, foto's of maquettes, steeds beschreven op objectniveau in het archiefbeschrijvingssysteem)
* Digitalisering tot A3-formaat


Deze handleiding is __niet__ van toepassing op:
* Bulkdigitalisering van archiefmateriaal (hele omslagen, dozen, of archiefreeksen)
* Digitaliseren boven A3-formaat

Deze handleiding is toegespitst op:
* Digitaliseren met de Epson scanner (actueel gebruikt apparaat)

# Goed om te weten voor het reproduceren
De algemene standaarden om goede reproducties te maken staan beschreven op de website CEST. Om te reproduceren met voldoende achtergrondkennis is het een goed idee om deze eerst door te nemen: https://www.projectcest.be/wiki/Richtlijnen

Verklarende woordenlijst:
* Master = de reproductie zoals die uit de scanner of het fototoestel komt. De master bewaren wij als archiefkopie.
* Archiefkopie = de reproductie in de hoogst mogelijke kwaliteit
* Reproductiekopie = het bestand van de hoogste kwaliteit dat resulteert na beeldbewerkingen op de master (bv. een beeld dat is rechtgezet, randen die zijn bijgesneden enz.)
* Raadpleegkopie = Een licht bestand, gecomprimeerd, voor publicatie op het web 

# De modelflow

![Modelflow](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/modelflow_digitize_A3.png)

## 1) Selectie van materiaal
Selecteer het digitaal materiaal in samenspraak met de collega's. Leg zoveel mogelijk op voorhand de datum vast waarop je de scanner wilt gebruiken en plan dit in met de digitaliseringsverantwoordelijke. Doe dit bv. op de collectiestaf.

## 2) Aanbrengen objectnummers
Iedere reproductie in onze digitale collectie moeten we eenduidig kunnen terugbrengen tot het origineel. Digitaliseer daarom nooit iets vooraleer je een objectnummer hebt toegevoegd aan het origineel. 

* Het objectnummer is de __onverbreekbare link__ tussen Archiefbeheersysteem (ABS) en object.
* __Elk objectnummer moet uniek zijn!__ ... over de hele collectie!
* Alle objectnummers volgen hetzelfde sjabloon met zeven cijfers: b. obj-0002355
	* Bij foto’s: breng dit met potlood aan op de achterkant van de foto
	* Bij tekeningen: breng dit met potlood aan op een papieren zuurvrije omslag
* Om uniciteit te verzekeren heeft iedere werknemer zijn eigen set aan objectnummers. Vraag deze set aan voor je begint te beschrijven. (Zie `Collectiebeheer/08_objectbeheer` op Sharepoint)

## 3) Minimaal beschrijven
Volgende velden moeten voor het digitaliseren ALTIJD ingevuld worden in het ABS:
* Objectnummer
* Objectnaam
* Titel
* Archief of collectie
* Container ID
* Afmetingen
* Conditiescore

Volgende velden worden bij voorkeur ingevuld INDIEN de info meteen afleidbaar is uit het stuk:
* Vervaardiger

Heb je weinig tijd, bouw de titel op als volgt: `<Objectnaam>, ref. <objectnummer>`

Heb je voldoende tijd, bouw de titel op als volgt:
`[Objectnaam] van/over/met... [onderwerp] van/ in het kader van/ ... [object/gebouw/infrastructuur/evenement] te [locatie] door [De maker van het object] (straatnaam huisnummer)`

## 4) Digitaliseren
Gebruik voor het digitaliseren de algemene Maccomputer. Deze heeft alle nodige programma's voor een goed digitaliseringsproces met de meest recente updates.

Moet je door omstandigheden toch gebruik maken van een andere computer, download die dan van deze website: https://epson.com/usa

### 4.1) Vooraf

* Reinig de plaat van de scanner zo proper mogelijk
* Reinig het origineel document zo proper mogelijk
* Zorg dat de scanner met USB is aangesloten aan de Mac
* Creëer een tijdelijke folder op de Mac waar je de bestanden opslaat. (__Opgelet!__ Zolang je bestanden enkel op de directory staan, worden deze niet gebackupt! Na het einde van je scanbeurt moeten deze worden verplaatst naar de verwerkingsschijf)
* Creëer een folder op de NAS-server in de folder `\DIGITIZE`. Vraag dit best aan de digitaliseringsverantwoordelijke, zodat de folder juist wordt geplaatst en benoemd. Op het einde van de dag, na je scanbeurt, plaats je de resultaten hiernaar over.
* Controleer of de software juist is ingesteld:
	* Modus: Fotomodus (is de professionele modus op Windows, meer instelmogelijkheid dan documentmodus)
	* Documentbron: Reflecterende of transparant (witte plaat uitnemen)
	* PPI: richten op 8000 px (Bij foto's of documenten groter dan A5: standaard max. 300 ppi)
	* Scanmodus: Standaard of Hoog
	* Kleurbeheer, Kleurcontrole: Continue automatische belichting uitzetten
	* Kleurbeheer, ColorSync, Doel: Adobe RGB
	* Beeldformaat: TIFF
	* Bestandsnaam: Geef de juiste bestandsnaam aan de scan. Maak gebruik van de aanduiding "M". [Zie onder](Digitaliseren-tot-A3-in-het-VAi#42-bestandsnaam-scan)
	* Map: (tijdelijk) Werkruimte kiezen, bv. op Desktop van de Mac
	* Geavanceerde instellingen: alles uit laten staan
	
### 4.2) Bestandsnaam scan
De bestandsnamen van de scans bevatten het objectnummer, het archiefnummer, een oplopend nummer (voor bijvoorbeeld voor of achterkant van een foto, of meerdere pagina's in een boek), de aanduiding M of B en de extensie van de scan.

Algemene info over[regels voor bestandsnaamgeving in het VAi](https://github.com/flanders-architecture-institute/digital-collections-kit/wiki/Digitaliseren---Codes-voor-bestandsnamen).

* Het objectnummer is het nummer dat je hebt toegekend aan het origineel en hebt genoteerd in het ABS, bv. "obj-0002359".
* Het archiefnummer is het nummer van het archief of de collectie waartoe het object behoort, bv. "0016-ENG" of "0099-CK".
* Het volgnummer volgt steeds het stramien "img-001", "img-002", "img-003"... , "img-010" etc. "img" staat voor "image". Ook is het belangrijk dat het nummer steeds drie cijfers heeft. Daarom maken we gebruik van voorloopnullen. Dit zorgt ervoor dat de scans op nummer worden gerangschikt in de Verkenner of Finder.
* "M" staat voor "Master": Het is het beeld zoals het uit de scanner komt, onbewerkt. "B" staat voor "Bewerkt". Doe je na digitalisering aanpassingen aan het beeld, met bv. Photoshop, dan geef je steeds de aanduiding "B" mee.
* De extensie geeft het bestandsformaat aan. Een tiff is ".tif", een jpeg is ".jpg"

Al deze elementen bind je aan elkaar met een underscore ("_"). __NIET__ met een koppelteken, want die gebruiken we voor de objectnummers, archiefnummers en volgnummers.
Uitzondering is de extensie, daar dient het punt als bindteken.

Gebruik dus volgend stramien:
`<objectnummer>_<archiefnummer>_img-<oplopendNummerMetDrieCijfers>_<M of B>.extensie`

Bijvoorbeeld:
* `obj-0002359_0016-ENG_img-001_M.tif`
* `obj-0002367_0016-ENG_img-004_B.jpg`

Voor de duidelijkheid: De bestanden die je maakt tijdens het digitaliseren krijgen __ALTIJD__ de aanduiding "M" mee!!


### 4.3) Scannen
* Zet "Thumbnails" uit
* Als je enkel bepaalde zones van het scanoppervlak wilt scannen, selecteer deze dan. Zorg dat je minstens een rand van een halve centimeter rond het document neemt. Op die manier hebben we steeds een bewijs dat het document in zijn volledigheid ingescand werd.

## 5) Post processing
Tijdens het post processen (nabewerken) maak je de reproductiekopie op basis van de master die uit je scanner komt. Nabewerken kan beeld per beeld in Photoshop. Je kunt ook meerdere beelden tegelijk (in batch) bewerken door gebruik te maken van Bridge. Deze handleiding gaat verder in op het gebruik van Bridge:

1. Maak eerst een kopie van je masterbestanden. Klik op "Bewerken" en vervolgens "Dupliceren".
1. Wijzig de naam van de bestanden van "M" naar "B". Dit doe je door alle gedupliceerde bestanden te selecteren, te klikken op "Extra" en vervolgens "Naam wijzigen in batch")
1. Doe de nodige bewerkingen op de B-bestanden. Tijdens de post processing doen we enkel roteren en bijsnijden:
	1. Roteren of rechtzetten. Probeer roteren zoveel mogelijk te vermijden door het origineel zo recht mogelijk in te scannen.
	1. Bijsnijden, croppen of kadreren. Op de reproductiekopie kunnen de randen volledig worden bijgesneden, zodat een mooi beeld ontstaat dat geschikt is voor website- of boekpublicatie.
1. Sla de bewerkte reproductiekopie op. Sla __NOOIT__ op met compressie, ook niet als die lossless is!!
1. Meer gespecialiseerde beeldbewerking wordt enkel gedaan door onze digitaliseringsverantwoordelijke.

## 6) Naar collectieschijf
Om alles vlot te laten verlopen is het aan te raden om de scans tijdens het werk op te slaan in een tijdelijke folder op de Mac. Ook het nabewerken gebeurt best in diezelfde folder op de Mac. Het is wel belangrijk dat je een dag werk steeds opslaat in de verwerkingsruimte op de NAS server, in de folder `\DIGITIZE`. Eenmaal op de NAS zorgt de digitaliseringsverantwoordelijke voor:
* Controle van scankwaliteit, volledigheid en bestandsnaamgeving
* Het creëren van de raadpleegkopieën in JPEG (Compressie 1:10)
* Meer gespecialiseerde bestandsbewerkingen

Na controles en bewerkingen plaatst de digitaliseringverantwoordelijke de voltooide reproducties op de collectieschijf:
* De master images komen in `\IMG-coll\01_master`
* De reproductiekopieën komen in `\IMG-coll\02_repro`
* De raadpleegkopieën komen in `\IMG-coll\03_access`