Imagemagick is heel geschikt om in batch afbeeldingen te bewerken. Onderstaande tips gaan uit van gebruik in een Windowsomgeving.

# Basic gebruik: Meerdere bestanden in folders en subfolder converteren 

Zorg er eerst voor dat Imagemagick in je pathvariabele zit. Zorg er bij voorkeur voor dat je dit al doet van bij installatie. 

Werk hiervoor met een FOR /R-loop. Een FOR /R-loop zoekt recursief naar alle bestanden in een folder (en dus subfolders). Zie voor meer info [[deze pagina over basic command line gebruik|Basic command line processing]].

# Veelgebruikte Imagemagickscripts

## Converteren naar bv. jpg

Dit Powershellscript is geschreven in april 2022

```powershell
# Gestolen van: https://gist.github.com/curtisgibby/ebac612657d6ef71a32fe03e75bd07cf

$tifs = Get-ChildItem (".\*") -Filter *.tif # Tifs filteren

#De outputdirectory configuren = jpg in de current working directory
$scriptPath = $MyInvocation.MyCommand.Path
$scriptDirectory = Split-Path $scriptPath 

#Dit moet al bestaan
$outputDirectory = $scriptDirectory + "\jpg"

#De plaats van de magick executable, pas aan aan je eigen noden
$magickExePath = "C:\Program Files\ImageMagick-7-0-8\magick.exe"

#Uitvoering van een script op iedere tif.
ForEach($tif in $tifs) {
	Write-Host $tif # de tiff die wordt bewerkt wordt in de console gezet
	$tifQuoted = '"' + $tif + '"' # voor gebruik in de arguments ondeer
	
	$outputFile = Split-Path $tif.Basename -leaf #Basename schrapt extensie #leaf haalt alle path elementen weg van de parent directories.
	$outputFile = $outputFile + '.jpg' #extensie toevoegen
	
	$jpgPath = Join-Path -Path $outputDirectory -ChildPath $outputFile # folder en doelbestand samenvoegen
	
	$arguments = $tifQuoted,'-profile','C:\Windows\System32\spool\drivers\color\sRGB.icc',$jpgPath # Het IM commando
	& $magickExePath $arguments #Go!
}

#Plak dit script in een .ps1 bestand, bv. magic.ps1. Voer het uit in PS via .\magic.ps1
```

Dit Windows batchscript is geschreven in januari 2022

```bat
mkdir jpg
for %%f in ("*.tif") do ( 
	magick %%f -profile "C:\Windows\System32\spool\drivers\color\sRGB.icc" "jpg\%%~nf.jpg"
)
```

Met resize:
```bat
mkdir jpg
for %%f in ("*.tif") do ( 
	magick %%f -profile "C:\Windows\System32\spool\drivers\color\sRGB.icc" -resize 2000x2000 "jpg\%%~nf.jpg"
)
```

Dit script moet in de folder met de tiffs worden geplaatst en van daaruit worden uitgevoerd. Tiffs in subfolders worden niet verwerkt:
* een map 'jpg' wordt gemaakt waarin de jpegs worden opgeslagen
* het kleurprofiel wordt geconverteerd naar sRGB (zie https://imagemagick.org/script/command-line-options.php#profile)
* de afbeelding wordt eventueel geresized zodat ze past in een box van 2000x2000 pixels
* dezelfde bestandsnaam wordt gebruikt, met de extensie verwijderd. De jpg extensie wordt erachter gezet.

# Kleurprofielen

Het script gaat ervan uit dat het kleurprofiel geïnstalleerd is.
Ter info: Windows slaat kleurprofielen op in volgende folder: `C:\Windows\System32\spool\drivers\color` 

# Legacy (oude code)

## Bestandsmetadata extraheren

Dit doe je met identify. In plaats van een textfile, wil je de info meestal in een csv, die je kunt inlezen in Excel.

`DO (magick identify "%f" >> log.csv)`

Dit geeft je erg basale informatie. Enorm uitgebreide info over alles wat je maar wil kun je doen door `-verbose` toe te voegen aan je statement. Dit werkt niet goed met een loop, want het geeft geen gestructureerde informatie.

## Converteren, resizen en resolutie aanpassen

`DO (magick mogrify -resize 2000x2000 -density 300 -format jpg -verbose "%f" >> log.txt) `

* `-resize 2000x2000` geeft aan dat de afdrukgrootte van je bestand moet passen binnen een box van 2000 bij 2000 pixels.
* `-density 300` verandert de resolutie in 300 ppi
(Dit gebruiken we bv. om bestanden te harmoniseren voor www.designerfgoed.be)

## Resulterende bestanden in een andere folder laten opslaan

Wil je dat de resulterende bestanden in een andere folder worden opgeslagen? voeg dan een destinatiepath toe. Deze folder moet al bestaan.

`DO (magick mogrify -path <path/to/destination> -resize 2000x2000 -density 300 -format jpg -verbose "%f" >> log.txt) `