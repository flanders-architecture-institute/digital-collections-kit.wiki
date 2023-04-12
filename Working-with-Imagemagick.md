Imagemagick is heel geschikt om in batch afbeeldingen te bewerken. Onderstaande tips gaan uit van gebruik in een Windowsomgeving.

# Basic gebruik: Meerdere bestanden in folders en subfolder converteren 

Zorg er eerst voor dat Imagemagick in je pathvariabele zit. Zorg er bij voorkeur voor dat je dit al doet van bij installatie. 

Werk hiervoor met een FOR /R-loop. Een FOR /R-loop zoekt recursief naar alle bestanden in een folder (en dus subfolders). Zie voor meer info [[deze pagina over basic command line gebruik|Basic command line processing]].

# Veelgebruikte Imagemagickscripts

## Converteren naar bv. jpg

Dit Powershellscript is geschreven in september 2022

```powershell
# Gebaseerd op een script van: https://gist.github.com/curtisgibby/ebac612657d6ef71a32fe03e75bd07cf

#Geef hier de folder in met de TIFFs (ook subfolders worden meegenomen)
$inputDirectory = "Een\folder\met\tiffs"

#Geef hier de twee outputdirectories. Zorg ervoor dat deze al bestaan.
#No colourmanagement kan leiden tot betere resultaten. Vandaar de twee opties.
$outputDirectory1 = "Een\output\directory\voor\colourmanaged\images"
$outputDirectory2 = "Een\output\directory\voor\niet-colourmanaged\images"

#De plaats van de magick executable, pas aan aan je eigen noden
$magickExePath = "C:\Program Files\ImageMagick-7-0-8\magick.exe" # Plak hier het path naar je magick.exe bestand
$sRGBPath = "C:\Windows\System32\spool\drivers\color\sRGB.icc" # Plak hier het path naar je icc bestand

#Doe de -Recurse weg als je niet wil zoeken in subfolders
$tifs = Get-ChildItem -Path $inputDirectory -Filter *.tif -Recurse # Lijst van TIFFs in de subfolders

#Uitvoering van een script op iedere tif - MET colour management.
ForEach($tif in $tifs) {
	Write-Host $tif # de tiff die wordt bewerkt wordt in de console gezet
	$tifQuoted = '"' + $tif + '"' # voor gebruik in de arguments onder
	
	$outputFile = Split-Path -Path $tif -LeafBase #LeafBase schrapt extensie en voorgaande niveaus (Powershell 7 nodig).
	$outputFile = $outputFile + '.jpg' #nieuwe extensie toevoegen
	$jpgPath1 = Join-Path -Path $outputDirectory1 -ChildPath $outputFile # outputfolder en doelbestand samenvoegen
	$jpgPath2 = Join-Path -Path $outputDirectory2 -ChildPath $outputFile # outputfolder en doelbestand samenvoegen
	
	# if statement controleert of het doelbestand al bestaat (bv. om te hernemen wanneer een eerdere operatie onderbroken is)
	if (Test-Path $jpgPath1) {
		
		Write-Output "File ", $jpgPath1, "already exists"
	}
	else
	{
		$arguments = $tifQuoted,'-profile', $sRGBPath, '-resize', '1998x1998', '-quality', '90%', $jpgPath1 # Het IM commando
		& $magickExePath $arguments
	}
	
	if (Test-Path $jpgPath2) {
		
		Write-Output "File ", $jpgPath2, "already exists"
	}
	else
	{
		$arguments = $tifQuoted,'-strip','-profile', $sRGBPath, '-resize', '1998x1998', '-quality', '90%', $jpgPath2 # Het IM commando
		& $magickExePath $arguments
	}	
}

#Plak dit script in een .ps1 bestand, bv. magic.ps1. Voer het uit in PS via .\magic.ps1
```

Uitleg:
* Wordt opgeslagen in een map voor colour managed beelden en non colour manged beelden. Non colour managed kan betere resultaten geven.
* het kleurprofiel wordt geconverteerd naar sRGB (zie https://imagemagick.org/script/command-line-options.php#profile)
* de afbeelding wordt eventueel geresized zodat ze past in een box van 1998x1998 pixels 
* voor de JPG wordt 90 % compressie gebruikt
* dezelfde bestandsnaam wordt gebruikt, met de extensie verwijderd. De jpg extensie wordt erachter gezet.
* doe je de opdracht opnieuw omdat het script is onderbroken, dan worden al geconverteerde tiffs geskipped.

Het script gaat ervan uit dat het kleurprofiel geïnstalleerd is.
Ter info: Windows slaat kleurprofielen op in volgende folder: `C:\Windows\System32\spool\drivers\color`

Beeldformaten voor online weergave:
* 1998x1998 voor foto's, dia's, schetsen en andere beelden (1998 is de langste zijde van de verhouding van 2K voor gewone media, zie https://en.wikipedia.org/wiki/2K_resolution)
  * Filesize: Ongeveer 400 Kb voor jpeg, 24 bits, compressie 90 %
* 4000 x 4000 Plannen en andere documenten met veel details.
  * Filesize: Ongeveer 1,63 MB voor jpeg, 24 bits, compressie 90 %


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

## script van april 2022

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

Imagemagick voorbeelden

```bat 
magick %%f -profile "C:\Windows\System32\spool\drivers\color\sRGB.icc" "jpg\%%~nf.jpg"
```

Met resize naar 1998x1998:
```bat
magick %%f -profile "C:\Windows\System32\spool\drivers\color\sRGB.icc" -resize 1998x1998 "jpg\%%~nf.jpg"
)
```