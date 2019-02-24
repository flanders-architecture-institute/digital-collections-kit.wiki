Imagemagick is heel geschikt om in batch afbeeldingen te bewerken. Onderstaande tips gaan uit van gebruik in een Windowsomgeving.

# Basic gebruik: Meerdere bestanden in folders en subfolder converteren 

Werk hiervoor met een FOR /R-loop. Een FOR /R-loop zoekt recursief naar alle bestanden in een folder (en dus subfolders). Per bestand kun je een ImageMagickcommando (of andere commando's) laten uitvoeren: 

_(indien imagemagick niet in pathvariabele)_ 

`FOR /R %f IN (*.jp2) DO "path\to\mogrify.exe" -format jpg -verbose "%f" >> log.txt `

_(Indien imagemagick wel in pathvariabele)_ 

`FOR /R %f IN (*.jp2) DO mogrify -format jpg -verbose "%f" >> log.txt` 

**Let op met mogrify!!** Het kan originele bestanden wijzigen!! Er is geen risico wanneer je een formaat specificeert of een ander path.

## Uitleg bij script
FOR /R %f IN (*.jp2): de command line zoekt recursief doorheen subfolders (FOR /R) naar bestanden die met hun bestandsnaam eindigen op .jp2 (IN (*.jp2)). Telkens er een resultaat wordt gevonden, wordt dit tijdelijk opgeslagen in de parameter %f. 

Bij elk nieuw resultaat wordt de imagemagick-functie "mogrify" aangeroepen (DO mogrify) 

Het gevonden bestand ("%f") wordt omgezet naar het formaat jpg (-format jpg) en dit wordt uitgebreid gedocumenteerd in het command line venster (-verbose). 

De uitgebreide documentatie van de actie wordt opgeslagen in het tekstbestand log.txt. (>> log.txt). Dit is nodig omdat er fouten kunnen gebeuren. 

## Resultaat: 

In dezelfde folder als de moederbestanden (in dit geval de JPEG2000's) verschijnen JPEG-raadpleegbestanden, met dezelfde naam, maar met extensie .jpg. Vervolgens kunnen alle jpeg's in een aparte gespiegelde folderstructuur worden verplaatst. Dit kan met Robocopy commando.  

# Bestanden omzetten naar jpeg, ze resizen en de resolutie aanpassen
_(Gebruiken we bv. om bestanden te harmoniseren voor www.designerfgoed.be)_

`mogrify -path "y:\path\to" -resize 2000x2000 -density 300 -format jpg "y:\path\from\filename.tif" `
 
**Let op met mogrify!!** Het kan originele bestanden wijzigen!! Er is geen risico wanneer je een formaat specificeert of een ander path. Zorg er dus voor dat de parameter –format of –path altijd ingevuld staat!! Anders dreig je moederbestanden te overwriten!!

Bovenstaand script neemt een bestand "filename.tif", verandert de afdrukgrootte zodat deze past binnen een box van 2000 bij 2000 pixels, verandert de resolutie in 300 ppi en converteert het bestand naar jpeg. Het bestand wordt via de variabele "-path" naar een andere folder geplaatst. **Deze folder moet al bestaan.** 

Dit commando kan best worden toegepast met een FOR-loop (of een FOR /R-loop wanneer ook submappen moeten meegenomen worden), zie boven.

