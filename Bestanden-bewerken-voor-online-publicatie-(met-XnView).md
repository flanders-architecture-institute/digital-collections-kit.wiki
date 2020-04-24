Deze pagina gaat ervan uit dat je bestanden uit onze gedigitaliseerde collectie wilt ontsluiten op het web. Meestal hebben we hiervoor al standaard raadpleegbestanden. Dus gebruik deze in de mate van het mogelijke. Deze tool dient voor als je toch moet vertrekken vanuit onze archiefbestanden (de TIFF-bestanden). Omdat het mogelijk is dat je niet beschikt over een programma als Lightroom, geven we een handleiding voor de tool XnView. Deze kun je gratis downloaden. 

(!) XnView volstaat als programma ruimschoots om van archiefkopieën raadpleegkopieën te maken. Gebruik het niet om rechtstreeks bewerkingen te doen in de archiefkopie. Hiervoor is XnView helemaal niet geschikt. **Laat dit steeds over aan de digitaliseringsverantwoordelijke**.

Zie [[hieronder|Bestanden bewerken voor online publicatie (met XnView)#gimp-en-xnview]] voor info over waar je XnView kunt downloaden.

## 1) Open XnView

## 2) Open de Batch Processing bij Tools
De Batch Processing tool laat je toe om dezelfde bewerkingen te doen op meerdere bestanden.

![Batch Processing](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/xnview_batch_processing_1.png)

## 3) Bestanden toevoegen
Voeg de bestanden toe waarop je de bewerkingen wilt doen en geef bij `Directory` in naar welke map de bewerkte bestanden moeten worden weggeschreven. Zorg dat die map al bestaat. XnView maakt hem niet voor jou aan.

![Batch Processing](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/xnview_batch_processing_2.png)

## 4) Bepaal het bestandsformaat
Bepaal in welk bestandsformaat XnView de bewerkte bestanden moet opslaan. Je bewerkt voor web, dus dit is in 99 % van de gevallen Jpeg. Je kunt dit doen bij `Format`
* Wil je het originele bestandsformaat behouden, laat dan "Keep source format" ingecheckt.

![Batch Processing](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/xnview_batch_processing_3.png)

## 5) Geef (eventueel) extra instellingen over het bestandsformaat
Je kunt nog extra instellen hoe je Jpeg (of een ander bestandsformaat) precies moet worden gevormd. Je kunt de graad van compressie instellen, welke metadata moeten worden meegenomen van het bronbestand enz. Doorgaans volstaat het om de standaard instellingen te laten staan. (Hou "Keep ICC Profile" zeker ingecheckt)

![Batch Processing](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/xnview_batch_processing_4.png)

## 6) Geef aan welke andere bewerkingen moeten gebeuren op het bestand
Mogelijk wil je enkel TIFF migreren naar JPEG. Dan moet je niets meer instellen. Maar XnView kan ook meer. Deze acties vind je onder de tab `Transformations` (bovenaan).

### Kleur converteren naar sRGB

Niet verplicht, maar wel aanbevolen is om het kleurprofiel te migreren naar sRGB. Op die manier worden de kleuren in elke webbrowser goed weergegeven. Zie hieronder wat een kleurprofiel is en waarom dit een goede praktijk is.

Gebruik de functie `ICC Convert`

Je hoeft niets verder in te stellen. Zonder instellingen converteert XnView het kleurprofiel standaard naar sRGB.

![Batch Processing](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/xnview_batch_processing_5.PNG)

### De afbeelding kleiner maken

Mogelijk is het archiefbestand te groot en wil je het kleiner maken.

Gebruik de functie `Resize`. Hou `Keep ratio` aangevinkt. Dan wijzigt er niets aan de verhoudingen van je afbeelding. Via de "procent"-knop kun je instellen hoeveel procent je de afbeelding wilt verkleinen. Of je kunt een vast box aangeven waarbinnen de afbeelding moet passen. _(Meestal gebruik je procent)_

![Batch Processing](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/xnview_batch_processing_7.png)

# Achtergrondinfo
## GIMP en XnView
Bestandsbewerkingen gebeuren bij voorkeur in gespecialiseerde software als Adobe Photoshop en Lightroom. Een alternatieve combo die bovendien gratis is, zijn Gimp en XnView.

* Met GIMP bewerk je één bestand heel precies. Download: https://www.gimp.org/
* Met XnView kun je bestanden in batch bewerken. Download: https://www.xnview.com/en/

Let op!! Hoe specialer en veeleisender de bewerkingen zijn die je moet doen op afbeeldingen, hoe beter het is gebruik te maken van gespecialiseerde software zoals ze wordt geboden door Adobe.

## Het kleurprofiel (of ICC-profiel)

Het menselijke oog kan oneindig veel kleuren bevatten. Een kleurprofiel of kleurruimte komt neer op een soort van 'selectie' van de kleuren in dat gigantische spectrum van kleuren die ons oog kunnen zien + een bepaalde wijze om deze kleuren te coderen.

De impact van kleurprofielen op hoe een beeld wordt weergegeven in de browser is zichtbaar in de filegeschiedenis van dit beeld uit het archief van Engetrim: https://commons.wikimedia.org/wiki/File:Obj-0000183_0016-ENG_img-001_B.jpg

![Voorbeeld slecht kleurprofiel](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/colourprofile_example.png) 

De kleurprofielen die gebruikt worden voor weergave van kleur op een computerscherm zijn bv. RGB. RGB definieert alle kleuren door een combinatie van Red, Green, Blue. CMYK, het kleurprofiel voor printtoepassingen definieert alle kleuren door een combinatie van Cyaan, Magenta, Yellow en Key (zwart).

Samengevat: Een kleurprofiel bepaalt:
1. Hoe de kleur wordt gedefinieerd
1. Het aantal kleuren die worden gedefinieerd.

Ieder merk van fototoestel, scanner (of printer) kan zijn eigen kleurenprofiel hebben.

In ons geval - het digitaliseren van collectiestukken - zijn drie kleurprofielen voornamelijk relevant.

**sRGB**
sRGB is het meest universeel gekende kleurprofiel. Wanneer je kleur gecodeerd is in sRGB kun je er zeker van zijn dat ieder beeldprogramma, iedere webbrowser... de kleur correct weergeeft. Het nadeel van sRGB is dat het kleurprofiel niet zoveel kleuren kan definiëren. In die zin kun je het een beetje vergelijken met Esperanto. Wanneer je de kleur in een afbeelding opslaat in sRGB, verlies je dus kleurnuances - onherroepelijk!

**Adobe RGB en ecirgb-v2** 
Adobe RGB en ecirgb-v2 zijn ook zeer wijdverspreide kleurprofielen en zijn bovendien veel rijker zijn dan sRGB. Het is echter mogelijk dat bepaalde browsers of beeldsoftware niet overweg kunnen met deze beeldsoftware.

**Wanneer gebruik je welk kleurprofiel?**
* Adobe RGB of ecirgb-v2 voor onze moederbestanden en archiefkopieën (zoveel mogelijk informatie bewaren). In lijn met Project CEST proberen wij zoveel mogelijk het voorkeursprofiel **ecirgb-v2** toe te passen: https://www.projectcest.be/wiki/Richtlijn:Fotocollectie_digitaliseren
* sRGB voor onze raadpleegkopieën en publicatie op het web.

**Verhelderende video's**
* Een goed voorbeeld van hoe het ene kleurprofiel rijker kan zijn dan het andere wordt weergegeven op deze video: https://youtu.be/yxzWSR160ok
* Een goede algemene inleiding op kleurprofielen (eerste vier minuten): https://youtu.be/071XzduxEqI

## CMYK-profielen
We hebben het hierboven enkel gehad over RGB-profielen. RGB-profielen zijn profielen voor beeldschermen. Printers gebruiken een heel ander type kleurprofiel (dat meestal armer is in kleurnuances), de CMYK-profielen. Wanneer gedigitaliseerde bestanden moeten worden afgedrukt, is het dus mogelijk dat het kleurprofiel moet worden geconverteerd van ecirgb-v2 naar een CMYK-profiel.

(Geef deze vraag duidelijk mee aan de drukker) 

