# Batch verwerken in XnView stap voor stap
Deze pagina gaat ervan uit dat je bestanden uit onze gedigitaliseerde collectie wilt ontsluiten op het web. Meestal hebben we hiervoor al standaard raadpleegbestanden. Dus gebruik deze in de mate van het mogelijke. Deze tool dient voor als je toch moet vertrekken vanuit onze archiefbestanden (de TIFF-bestanden). Omdat het mogelijk is dat je niet beschikt over een programma als Lightroom, geven we een handleiding voor de tool XnView. Deze kun je gratis downloaden. Zie hieronder voor info over waar je XnView kunt downloaden

## 1) Open XnView
## 2) Open de Batch Processing bij Tools
De Batch Processing tool laat je toe om dezelfde bewerkingen te doen op meerdere bestanden.

![Batch Processing](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/xnview_batch_processing_1.png)

## 3) Bestanden toevoegen
Voeg de bestanden toe waarop je de bewerkingen wilt doen

![Batch Processing](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/xnview_batch_processing_2.png)

## 4) Bepaal het bestandsformaat
Bepaal in welk bestandsformaat XnView de bewerkte bestanden moet opslaan. Je bewerkt voor web, dus dit is in 99 % van de gevallen Jpeg.
* Wil je het originele bestandsformaat behouden, laat dan "Keep source format" ingecheckt.

![Batch Processing](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/xnview_batch_processing_2.png)


# Achtergrondinfo
## GIMP en XnView
Bestandsbewerkingen gebeuren bij voorkeur in gespecialiseerde software als Adobe Photoshop en Lightroom. Een alternatieve combo die bovendien gratis is, zijn Gimp en XnView.

* Met GIMP bewerk je één bestand heel precies. Download: https://www.gimp.org/
* Met XnView kun je bestanden in batch bewerken. Download: https://www.xnview.com/en/

Let op!! Hoe specialer en veeleisender de bewerkingen zijn die je moet doen op afbeeldingen, hoe beter het is gebruik te maken van gespecialiseerde software zoals ze wordt geboden door Adobe.

## Het kleurprofiel (of ICC-profiel)

Kleur kan op verschillende manieren worden gecodeerd. Bij de menselijke taal is dat ook zo: Een alternatieve code voor "rood" is "rouge", "red", "rot", "rosso" "أحمر" en ga zo maar verder. In principe kan ieder merk van fototoestel, scanner (of printer) zijn eigen manier hebben om "rood" te zeggen.

Wanneer mensen uit twee verschillende landen elkaar tegengekomen, wordt er overgeschakeld op een gedeelde taal. In ons geval is dat meestal Engels. De universele talen voor kleurprofielen zijn **eci-rgbv2**, **Adobe RGB** en **sRGB**.

* sRGB is het meest universeel gekende kleurprofiel. Wanneer je kleur gecodeerd is in sRGB kun je er zeker van zijn dat ieder beeldprogramma, iedere webbrowser... de kleur correct weergeeft. Het nadeel van sRGB is dat de taal niet zo "rijk" is. Op een bepaald ogenblik is er een grens aan de kleurnuances die je kunt uitdrukken. Je kunt het vergelijken met Esperanto.
* Adobe RGB en eci-rgbv2 zijn ook zeer verspreide kleurprofielen, die bovendien veel rijker zijn dan sRGB. Het is echter mogelijk dat bepaalde browsers of beeldsoftware niet overweg kan met ecirgb-v2.

Een goed voorbeeld van hoe het ene kleurprofiel rijker kan zijn dan het andere wordt weergegeven op deze video: https://www.youtube.com/watch?v=yxzWSR160ok

Daarom passen wij de kleurprofielen als volgt toe:
* Adobe RGB of ecirgb-v2 voor onze moederbestanden en archiefkopieën (zoveel mogelijk informatie bewaren). In lijn met Project CEST proberen wij zoveel mogelijk het voorkeursprofiel ecirgb-v2 toe te passen: https://www.projectcest.be/wiki/Richtlijn:Fotocollectie_digitaliseren
* sRGB voor onze raadpleegkopieën en publicatie op het web. (Een browser verwacht meestal sRGB)

## CMYK-profielen
We hebben het hierboven enkel gehad over RGB-profielen. RGB-profielen zijn profielen voor beeldschermen. Printers gebruiken een heel ander type kleurprofiel (dat meestal armer is in kleurnuances), de CMYK-profielen. Wanneer gedigitaliseerde bestanden moeten worden afgedrukt, is het dus mogelijk dat het kleurprofiel moet worden geconverteerd van ecirgb-v2 naar een CMYK-profiel.

(Geef deze vraag duidelijk mee aan de drukker) 

