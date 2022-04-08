#Robocopy

Robocopy komt standaard bij iedere Windows. Het is dé tool in Windows om robuust te kopiëren, zonder veel risico op informatieverlies en met uitgebreide mogelijkheden tot documentatie

## Manuals
De beste info over Robocopy: https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/robocopy

## Basic robocopy-sjabloon
In de meeste gevallen zullen volgende opties voor de werking van het VAi volstaan:

`robocopy <source-path> <destination-path> /copy:DAT /e /xc /xn /xo /log:testlog.txt /v /np`

* copy:DAT: Alle data, tijd en attributen worden ongewijzigd mee overgenomen
* /e wil zeggen dat er recursief wordt gewerkt. Dus alle subfolders van "source-path" worden meegenomen. /e wil zeggen dat ook lege mappen worden meegenomen. (Wil je enkel niet-lege folders, gebruik dan /s) 
* /xc, /xn, /xo: wil resp. Zeggen: exclude gewijzigde bestanden, exclude nieuwere bestanden, exclude oudere bestanden. Gebruik de drie opties om te voorkomen dat een reeds bestaande bestand met dezelfde naam wordt overgeschreven. (Gebruik dit wanneer er zich al content in je destinatiefolder bevindt
* /log:testlog.txt: Robocopy logt de hele actie in het bestand testlog.txt.
* /v: alle files worden mee in de log opgenomen
* /np: de voortgang wordt niet mee opgenomen. Dit zorgt ervoor dat de grootte van je logfile binnen de perken blijft. 

## Andere sjablonen
### Jpeg's afzonderen van TIFF-bestanden in een gespiegelde mappenstructuur
`robocopy <source-path> <destination-path> *.jpg /e /copy:DAT /log:testlog.txt /v /np`

Is een goede optie na bv. IMAGEMAGICK bewerkingen

Een andere optie is om i.p.v. jpeg-bestanden te selecteren om zware tiff-bestanden niet te selecteren. Gebruik in dat geval:

`robocopy <source-path> <destination-path> /xf *.tif /xf *.tiff /e /copy:DAT /log:testlog.txt /v /np`

# Kopiëren met Powershell
Extra controle bij het kopiëren heb je ook met Powershell. Wellicht maakt dit Robocopy op termijn overbodig.
Een basishandleiding over de Cmdlet `Copy-Item` vind je hier: https://adamtheautomator.com/copy-item/

### Jpegs afzonderen uit folders en samen kopiëren in één folder
Dit vereist dat alle bestandsnamen uniek zijn!!

`Get-Childitem -Path "E:\10195_17487_R_002" -recurse -filter *.jpg | Copy-Item -Destination "D:\dias_vai" -PassThru`

* -Path geeft het source path
* -recurse zegt dat in subfolders gezocht moet worden
* -filter neemt enkel jpeg-files voor rekening
* De bronbestanden worden vervolgens 'gepiped' naar de Copy-Item tool
* Deze kopieert naar de folder "D:\dias_vai"
* -PassThru zorgt voor output in de console om de voortgang in te schatten

Je kunt voor testredenen eerst de flag -WhatIf toevoegen om te kijken of inderdaad de juiste commando's zullen worden uitgevoerd.