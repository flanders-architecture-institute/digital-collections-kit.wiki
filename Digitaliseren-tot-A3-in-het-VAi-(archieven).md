# Scope van de handleiding
Deze handleiding is van toepassing op:
* Digitaliseren van volledige archiefgehelen (volledige projectdossiers, foto- of tekeningreeksen, steeds beschreven op archief- of bestanddeelniveau in het archiefbeschrijvingssysteem)
* Digitalisering tot A3-formaat


Deze handleiding is __niet__ van toepassing op:
* Selecties van enkelvoudig materiaal uit archiefgehelen. (Eén particuliere foto, één of twee tekeningen, m.a.w. materiaal dat registratie behoeft op objectniveau)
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

Binnen deze flow is het de bedoeling dat je al het materiaal binnen het gekozen archiefgeheel (archief, rubriek of bestanddeel) zo volledig mogelijk digitaliseert. Geef in het ABS goed aan wat gedigitaliseerd is en wat niet.
Leg zoveel mogelijk op voorhand de datum vast waarop je de scanner wilt gebruiken en plan dit in met de digitaliseringsverantwoordelijke. Doe dit bv. op de collectiestaf.

## 1) Registratie in het ABS
Iedere reproductie in onze digitale collectie moeten we eenduidig kunnen terugbrengen tot het archiefbestandeel waaruit het komt. Het origineel moet eenvoudig kunnen teruggevonden binnen het archief. Digitaliseer daarom nooit iets vooraleer het archiefbestanddeel is geregistreerd in het ABS.

* Het referentienummer van het archiefbestanddeel is de __onverbreekbare link__ tussen Archiefbeheersysteem (ABS) en het archief.
* Het referentienummer keert steeds terug in de bestandsnaam van de digitale reproductie.

## 2) Minimaal beschrijven
Volgende velden voor het archiefbestanddeel moeten voor het digitaliseren ALTIJD ingevuld worden in het ABS:
* Referentienummer
* Titel
* Beschrijvingsniveau
* Bovenliggend niveau
* Topniveau
* (Bij voorkeur) Container ID

Bouw de titel voor projectdossiers op als volgt:
`Projectdossier van/over/met... [onderwerp] van/ in het kader van/ ... [object/gebouw/infrastructuur/evenement] te [locatie], [Land-indien-niet-België] ([straatnaam huisnummer])`

Bouw de titel voor andere soorten bestanddelen op als volgt:
`[Redactionele vorm] van/over/met... [korte inhoudsomschrijving]`

**Verzorg je titels!** Ze zijn het belangrijkste veld. Zie voor meer details onze handleiding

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
	* Bestandsnaam: Geef de juiste bestandsnaam aan de scan. Maak gebruik van de aanduiding "M". [Zie onder](Editing Digitaliseren tot A3 in het VAi (archieven))
	* Map: (tijdelijk) Werkruimte kiezen, bv. op Desktop van de Mac
	* Geavanceerde instellingen: alles uit laten staan
	
### 4.2) Bestandsnaam scan
De bestandsnamen van de scans bevatten het `referentienummer`, eventueel een `containernummer`, een `oplopend nummer`, de aanduiding `r of v`, de aanduiding `M of B` en de extensie van de scan.

Meer algemene info over de [regels voor bestandsnaamgeving in het VAi](https://github.com/flanders-architecture-institute/digital-collections-kit/wiki/Digitaliseren---Codes-voor-bestandsnamen).

* Het referentienummer is het nummer van het archiefbestanddeel dat je hebt beschreven in het ABS. De `/` dien je te vervangen door een `_`, bv. `0006-PS_0227`.
* Het containernummer is _optioneel_ en dient enkel te worden gebruikt indien echt nodig is of een meerwaarde inhoudt (bv. wanneer er heel veel containers zijn). Dit kan verschillende vormen aannemen, afhankelijk van het archief. Essentie is dat het containernummer voorafgegaan wordt door `con-`. `con` staat voor container.  Gebruik voorloopnullen voor de containernummers zodat ze juist worden gerangschikt. Bv. `con-sd01`, `con-sd02`, ... , `con-sd11`
* Het oplopend nummer volgt steeds het stramien `img-001`, `img-002`, `img-003`... , `img-010` etc. `img` staat voor "image". Ook is het belangrijk dat het nummer steeds drie cijfers heeft. Daarom maken we gebruik van voorloopnullen. Dit zorgt ervoor dat de scans op nummer worden gerangschikt in de Verkenner of Finder. Gaat het echt om heel veel materiaal, dan kunnen vier cijfers worden gebruikt.
* "M" staat voor "Master": Het is het beeld zoals het uit de scanner komt, onbewerkt. "B" staat voor "Bewerkt". Doe je na digitalisering aanpassingen aan het beeld, met bv. Photoshop, dan geef je steeds de aanduiding "B" mee.
* De extensie geeft het bestandsformaat aan. Een tiff is ".tif", een jpeg is ".jpg"

Al deze elementen bind je aan elkaar met een underscore ("_"). __NIET__ met een koppelteken, want die gebruiken we voor de objectnummers, archiefnummers en volgnummers.
Uitzondering is de extensie, daar dient het punt als bindteken.

Gebruik dus volgend stramien:
`<referentienummer>_img-<oplopendNummerMetDrieCijfers>_<M of B>.extensie`
Bijvoorbeeld:`0006-PS_0227_img-001_M.tif`

Of bij containernummer:
`<referentienummer>_<containernummer>_img-<oplopendNummerMetDrieCijfers>_<M of B>.extensie`
Bijvoorbeeld: `0197-TOP_0001_con-001_img-012_M.jpg`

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