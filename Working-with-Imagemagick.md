Imagemagick is heel geschikt om in batch afbeeldingen te bewerken. Onderstaande tips gaan uit van gebruik in een Windowsomgeving.

# Basic gebruik: Meerdere bestanden in folders en subfolder converteren 

Zorg er eerst voor dat Imagemagick in je pathvariabele zit. Zorg er bij voorkeur voor dat je dit al doet van bij installatie. 

Werk hiervoor met een FOR /R-loop. Een FOR /R-loop zoekt recursief naar alle bestanden in een folder (en dus subfolders). Zie voor meer info [[deze pagina over basic command line gebruik|Basic command line processing]].

# Veelgebruikte Imagemagickscripts

## Bestandsmetadata extraheren

Dit doe je met identify. In plaats van een textfile, wil je de info meestal in een csv, die je kunt inlezen in Excel.

`DO (magick identify "%f" >> log.csv)`

Dit geeft je erg basale informatie. Enorm uitgebreide info over alles wat je maar wil kun je doen door `-verbose` toe te voegen aan je statement. Dit werkt niet goed met een loop, want het geeft geen gestructureerde informatie.

Wil je gestructureerde informatie met het `-verbose` statement? Dan is CSV hier niet meer voor geschikt. Vraag in de plaats een JSON-file. Dit doe je gek genoeg niet meer met identify, maar met convert.

`FOR /R %f IN (*.*) DO (magick convert -verbose "%f" json: >> jsonlog.json)` ___ Dit werkt nog niet optimaal --WL ___

## Converteren naar bv. jpg

Het is meestal het handigst om te werken met mogrify, dat is gemaakt om meerdere bestanden tegelijk te bewerken. **Let op met mogrify!!** Het kan originele bestanden wijzigen!! Er is geen risico wanneer je een formaat specificeert of een ander path.

`DO (magick mogrify -format jpg -verbose "%f" >> log.txt)`

## Converteren, resizen en resolutie aanpassen

`DO (magick mogrify -resize 2000x2000 -density 300 -format jpg -verbose "%f" >> log.txt) `

* `-resize 2000x2000` geeft aan dat de afdrukgrootte van je bestand moet passen binnen een box van 2000 bij 2000 pixels.
* `-density 300` verandert de resolutie in 300 ppi
(Dit gebruiken we bv. om bestanden te harmoniseren voor www.designerfgoed.be)

## Resulterende bestanden in een andere folder laten opslaan

Wil je dat de resulterende bestanden in een andere folder worden opgeslagen? voeg dan een destinatiepath toe. Deze folder moet al bestaan.

`DO (magick mogrify -path <path/to/destination> -resize 2000x2000 -density 300 -format jpg -verbose "%f" >> log.txt) `