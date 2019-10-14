Deze handleiding is voornamelijk voor windowsomgevingen. We geven ook de Linuxopties (= de Mac-opties)

# Veeery basic

* Terminal openen: Tik 'cmd' in bij je startscherm (Linux: Terminal)
* Inhoud van map weergeven: `dir` (Linux: `ls`)
* Gaan naar een subfolder: `cd <directory>` (Linux: idem)
* Gaan naar een specifieke folder: `cd <absolute-file-path>` (Linux: idem)
* Gaan naar een specifieke folder met spaties of vreemde tekens in de naam, gebruik dan aanhalingstekens: `cd "<absolute-file-path>"` (Linux: idem)
* Gaan naar de bovenliggende folder: `cd ..`
* Herhaal je vorige commando: Klik op het pijltje naar boven (Linux: idem)
* Een folder maken en een folder vernietigen: `MKDIR <newfolder>` en `RMDIR <newfolder>`
* Bestandseigenschappen achterhalen: `attrib <file>`
* Bewaar de output van de terminal in een textfile: `dir > output.txt`

# Looping
## Per file
De windows command line geeft verschillende types van loopen, maar degene die voor archivarissen het meest handig is, is de FOR /R loop. FOR geeft aan dat dezelfde opdracht moet worden gedaan voor ieder bestand in een folder. /R geeft aan dat dit ook moet gebeuren voor bestanden in subfolders van de folder (R staat voor recursive).

Bv. je wil een Imagemagick commando laten uitvoeren op ieder bestand:

`FOR /R %f IN (*.*) DO (magick mogrify -format <naam formaat> -verbose "%f") > log.txt`

_Uitleg bij script:_
* Ieder bestand in de folder en subfolders wordt opgehaald en in parameter `%f` gestoken. De parameter is steeds % en letter. In batchscripts: %%letter dus `%%f`.
* `IN (*.*)` geeft aan dat alle (beeld)bestanden moeten worden geselecteerd. Wil je bv. enkel werken op TIFF's, noteer dan * `IN (*.tif)`
* Achter `DO` verschijnt wat je precies wilt doen met het bestand. In dit geval is dit een imagemagick commando met i.p.v. de filename de parameter in aanhalingstekens. Voor de veiligheid plaats je dit tussen haakjes (om geen apart logbestand te creëren per actie bijvoorbeeld)

Levensecht voorbeeld: 

`FOR /R %f IN (*.jp2) DO (magick mogrify -format jpg -verbose "%f" >> log.txt)`

## Per directory
Soms moet je geen commando's geven per file maar per directory. Gebruik daarvoor `FOR /D`.

Levensecht voorbeeld:

`FOR /D %d IN (*) DO (dir "%d")`

Dit is gewoon een dir-operatie op alle directories in een folder. `IN (*)` is feitelijk overbodig maar moet worden genoteerd. Het betekent gewoon dat alle folders moeten geselecteerd worden.

# Docu & manuals
* Volledige lijst van commando's voor naslag: https://docs.microsoft.com/en-us/windows-server/administration/windows-commands/windows-commands



