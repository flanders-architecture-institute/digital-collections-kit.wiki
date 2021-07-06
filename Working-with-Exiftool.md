## Image metadata exporteren naar een csv

Ga naar de folder met de exiftool.exe (of zet exiftool in je PATH variabele).

`exiftool -csv "path\to\dir\with\images" > a.csv`

## Image metadata exporteren naar een csv, recursief, enkel voor tiff (extensie .tif)

Ga naar de folder met de exiftool.exe (of zet exiftool in je PATH variabele).
`exiftool -r -csv -ext tif "path\to\dir\with\images" > a.csv`

(Enkel tif en jpg)

`exiftool -r -csv -ext tif -ext jpg "path\to\dir\with\images" > a.csv`

## Metadatavelden rechtstreeks weergeven in Exif-formaat 

gebruik de "-s flag"

`exiftool -s "C:\Users\Wim Lo\Desktop\Jos de Beer\jpgsrgb\obj-0002528_0038-JDB_img-001_B_1.jpg"`

## Image metadata rechtstreeks toevoegen of wijzigen via de command line

Dezelfde metadatawaarde toevoegen aan alle bestanden in een folder, bv. een copyright notice:

`exiftool -CopyrightNotice="This work is licensed under a Creative Commons Public Domain Mark 1.0 License" "C:\Users\Wim Lo\Desktop\Jos de Beer\jpgsrgb"`

Een metadatawaarde toevoegen aan een specifiek bestand, bv. ArtworkSource:

`exiftool -ArtworkSource="Jos De Beer collection, Collection Flanders Architecture Institute - Collection of the Flemish Community" "C:\Users\Wim Lo\Desktop\Jos de Beer\jpgsrgb\obj-0002618_0038-JDB_img-001_B.jpg"`

## Image metadata rechtstreeks toevoegen of wijzigen via een csv-bestand

Per definitie doe je dit met een reeks beelden in een folder.
Pas de wijzigingen toe in de csv. Laad vervolgens de csv op met volgend commando:

`exiftool -csv=20200414.csv "C:\Users\Wim Lo\Desktop\Jos de Beer\jpgsrgb" `

## Een goede voorbeeldcase
https://www.projectcest.be/wiki/Publicatie:Upload_van_reproducties_van_kunstwerken_uit_het_Groeningemuseum_op_Wikimedia_Commons