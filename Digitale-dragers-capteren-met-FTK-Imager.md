# Handleiding FTK Imager voor gebruik met CD's en DVD's

Om het publiek op duurzame wijze toegang te verlenen tot de inhoud van digitale gegevensdragers, dus zonder het nadeel van bijvoorbeeld mechanische slijtage, is het aangewezen de inhoud van deze gegevensdragers te kopiëren naar een publiek toegankelijke server. Het gaat hier concreet over gegevensdragers van het schrijfbare (CD-R/DVD+-R) en herschrijfbare soort (CD-RW/DVD+-RW, microfloppy HD). Er wordt zowel in een totaalkopie in de vorm van een enkelvoudig ISO-bestand als in een kopie van de afzonderlijke bestanden met behoud van de mappenstructuur voorzien. Tegelijk wordt voorzien in controle over de integriteit van bestanden wat zeer belangrijk is bij digitaal archiveren. Omdat de capaciteit van optische schijven hoog kunnen oplopen en het lezen via de optische stations relatief traag gebeurt wordt geopteerd om eerst een ISO-bestand van de gehele schijfinhoud te maken. De volgende stappen zoals het hashen van bestanden en exporteren van mappen en bestanden gebeurt dan vanuit dit ISO-bestand. Dit gaat aanzienlijk sneller.

Het hashen van een bestand is het genereren van een unieke code met een vaste lengte bestaande uit een reeks letters en cijfers op basis van de inhoud van het bestand. Indien de inhoud van het bestand wijzigt dan wijzigt eveneens deze code. Hiermee controleren we de integriteit en geldigheid van een bestand. AccessData FTK Imager genereert wat men MD5 en SHA1 hash codes noemt en plaatst deze in een spreadsheetbestand samen met de geassocieerde bestandsnamen.

Via het toevoegen van een 'Evidence Item' in FTK Imager wordt de volledige structuur op de schijf of in het ISO-bestand weergegeven als een zogenaamde 'Evidence Tree'. Men kan dan kiezen vanaf waar men een hash list van bestanden of de bestanden zelf wil exporteren. Niet overal binnen de 'Evidence Tree' zijn deze functies mogelijk. Via de 'Evidence Tree' kan men zien hoeveel en welke soort van bestandssystemen er zijn op de schijf zo ook hoeveel schrijfsessies (Sessions) en sporen (Tracks) gemaakt werden. Niet alle bestandssystemen zijn leesbaar door het Windows besturingssysteem zoals bijvoorbeeld het HFS-bestandssysteem van Apple. Via FTK Imager zijn deze bestanden wel toegankelijk.

**FTK Image download:**
FTK Imager is gratis te downloaden via de downloadpagina van AccessData: https://accessdata.com/product-download. Onderhevige handleiding is gemaakt in de veronderstelling FTK Imager gebruikt wordt binnen het Microsoft Windows 10 besturingssysteem met toegang tot een optisch CD/DVD schijfstation. 

**VOORBEREIDING:**
De hoezen van de CD's en DVD's moeten eerst worden voorzien van een etiket met daarop het referentienummer (nnnn-LLL) met daaronder een volgnummer bestaande uit 4 cijfers met voorloopnullen. Dan worden de informatiedragers geregistreerd in een excel bestand (https://docs.google.com/spreadsheets/d/1ngKfmYj84UYavOfgWPub6TZJnAMKmCkqv0d4xbwwch0/edit#gid=0) samen met de beschrijving door de originele archiefvormer. De beschrijvingen op de hoes, een label en eventueel op de CD zelf worden gegroepeerd en gescheiden door een puntkomma. In dezelfde registratie-excel wordt tijdens het capteren aangeduid of de captatie al dan niet mogelijk was. Daarvoor is een kolom voorzien. Daarin vult men 'OK, ' of 'FAIL, ' gevolgd met de datum volgens het JJJJ/MM/DD stramien. De kolom rechts ernaast voorziet in plaats voor verder commentaar over wat er mis ging. Eenmaal de captatie van een batch voltooid is verifieert men of de ISO bestanden gemaakt door het FTK programma al dan niet met succes konden gelezen worden door het gratis te downloaden DEAMON Tools Lite programma (https://www.daemon-tools.cc/eng/products/dtLite). Lokaal moet een map aangemaakt worden met als benaming 'Captatie nnnn-LLL' waarvan nnnn-LLL het referentienummer is die gebruikt wordt in het archief. Die staat normaal geschreven op de doos waarin de informatiedragers zich bevinden samen met de container ID. Binnen deze map worden twee extra mappen aangemaakt met benaming respectievelijk '01_diskImages' en '02_files'.

Methodiek voor het capteren van floppies is bijna hetzelfde en wordt helemaal onderaan uitgelegd.

Hieronder de opstelling voor het capteren van CD's en DVD's.

![FTK Image start grafische gebruiksomgeving](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/00_FTK_Imager-setting-CDDVDRW.jpg)

Hieronder de opstelling voor het capteren van floppy's. Let op de 'Tableau' write-block die geplaatst wordt tussen de floppy drive en de computer.

![FTK Image start grafische gebruiksomgeving](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/34_01_Write-block-floppy.jpg)

![FTK Image start grafische gebruiksomgeving](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/34_02_Write-block-floppy.jpg)

![FTK Image start grafische gebruiksomgeving](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/34_03_Write-block-setting-floppy.jpg)


***
## 1. Aanmaken van het image bestand

Eenmaal opgestart ziet de grafische gebruiksomgeving van FTK Imager er uit als de afbeelding hieronder.

![FTK Image start grafische gebruiksomgeving](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/01_FTK_Imager_start.png)

We voegen we een `Evidence Item` toe via het dropdown-menu **File -> Add Evidence Item**.

![FTK Image add evidence tree](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/02_FTK_Imager_add-evidence-item.png)

Kies `Logical Drive` uit de aangeboden opties en klik dan op `Volgende`.

![FTK Image kies Logical Drive](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/03_FTK_Imager_select-logical-drive.png)

Kies uit de reeks aangeboden schijfstations de letter van het optisch schijfstation en klik vervolgens op `Finish`.

![FTK Image choose drive letter](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/04_FTK_Imager_choose-drive-letter.png)

Na verloop van tijd zou het onderstaand scherm zichtbaar moeten zijn.

![FTK Image folded evidence tree](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/05_FTK_Imager_evidence-tree-folded.png)

Via het dropdown-menu **File -> Export Disk Image** wordt het `Create Image` dialoogvenster geopend.

![FTK Image export disk image](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/06_FTK_Imager_export-disk-image.png)

Hieronder het `Create Image` dialoogvenster. Zorg dat alle drie opties aangevinkt staan: `Verify images after they are created`, `Precalculate Progress Statistics` en `Create directory listings of all files in the image after they are created`.

![FTK Image create image](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/07_FTK_Imager_create-image-window.png)

In het `Create Image` dialoogvenster klikken we op `Add` en kennen we een Image Filename toe aan het te creëren image bestand volgens het nnnn-LLL_xxxx stramien en zonder extensie zoals staat op de hoes of jewel-case van de informatiedrager. Vervolgens klikken we op `Browse` zoals hieronder afgebeeld. Kies de map `01_diskImages` als uiteindelijke bestemming van het image bestand en klik dan op `OK`. FTK Imager zal naast het image bestand nog andere bestanden toevoegen die refereren naar de inhoud van het image bestand.

![FTK Image export disk image destination](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/08_FTK_Imager_export-disk-image-destination.png)

Klik op `voltooien` om terug te gaan naar het `Create Image` dialoogvenster.

![FTK Image select image destination en voltooien](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/09_FTK_Imager_select-image-destination-en-voltooien.png)

Alles staat nu klaar voor de creatie van het image bestand. Klik op `Start` om te captatie te laten beginnen. 

![FTK Image create image window ready](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/10_FTK_Imager_create-image-window-ready.png)

Men kan de voortgang van de captatie volgen zoals hieronder afgebeeld.

![FTK Image create image window ripping](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/11_FTK_Imager_create-image-window-ripping.png)

Bij een succesvolle afloop verschijnt een nieuw dialoogvenster. Die mag je sluiten. In het `Creating Image` dialoogvenster kan je op `Image Summary ...` klikken om het captatierapport te raadplegen. Daarna mag je dit dialoogvenster ook sluiten.

![FTK_Imager_create image window ripping ready](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/12_FTK_Imager_create-image-window-ripping-ready.png)

De volgende acties worden niet meer vanuit de optische schijf maar rechtstreeks vanuit het zonet gecapteerd image bestand uitgevoerd. Eerst wordt de huidige `Evidence Tree` opgekuist. Selecteer daarom de letter die overeenkomt met het station waarin onze schijf zich bevindt en ga dan naar **File -> Remove Evidence Item**. Je kan ook gewoon zonder meer **Remove All Evidence Items** kiezen. Dit gaat sneller om de `Evidence Tree` volledig op te kuisen.

![FTK_Imager_remove evidence item](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/13_FTK_Imager_remove-evidence-item.png)

Inspectie van de bestanden in de folder '01_diskImages' geeft ons onderstaand resultaat. Zoals we kunnen zien heeft FTK Imager buiten het image bestand nog 3 extra bestanden gegenereerd die informatie bevatten rond de inhoud van het image bestand.

![FTK Image ISO file made](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/14_FTK_Imager_ISO-file-made.png)


***
## 2. Aanmaken van file hash lijstbestand en exporteren van bestanden uit het door FTK gecreëerde image bestand

We voegen we een `Evidence Item` toe via het dropdown-menu **File -> Add Evidence Item**.

![FTK Image add evidence tree](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/02_FTK_Imager_add-evidence-item.png)

Kies `Image File` uit de aangeboden opties en klik dan op `Volgende`.

![FTK Imager select image file](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/15_FTK_Imager_select-image-file.png)

Klik op `Browse` en navigeer naar het image bestand van dewelke je de bestanden wil hashen. Deze staat in de folder genaamd 01_diskImages. Klik op `Finish` wanneer je daarmee klaar bent.

![FTK Imager import disk image finish](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/17_FTK_Imager_import-disk-image-finish.png)

Eenmaal het image bestand geïmporteerd is kan je haar structuur zichtbaar maken door op het `+` tekentje te klikken links van de image bestandsnaam binnen de `Evidence Tree`. Je kan telkens weer op `+` tekens klikken om verder binnen de vertakkingen van de structuur te gaan. Wat ons interesseert is de folder met daarin de bestanden volgens het Joliet bestandssysteem. Het is van deze versie dat we van de bestanden een File Hash List zullen exporteren. (Is het Joliet bestandssysteem niet aanwezig kies dan het UDF bestandsysteem. Is er geen UDF bestandssysteem kies dan het ISO9660 bestandssysteem). Klik op de rechtermuisknop op de Joliet folder binnen de `Evidence Tree` en kies `Export File Hash List`.

![FTK_ Imager disk image unfolded](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/18_FTK_Imager_disk-image-unfolded.png)

Navigeer naar de 01_diskImages folder en geef een bestandsnaam voor de `Export File Hash List` volgens het nnnn-LLL_0001 stramien gevolgd door '-hash'.

![FTK Imager file hash list filename](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/19_FTK_Imager_file-hash-list-filename.png)

Om de bestanden zelf te exporteren kiezen we `Export Files` in plaats van `Export File Hash List`.

![FTK Imager disk image unfolded export files](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/20_FTK_Imager_disk-image-unfolded-export-files.png)

Navigeer naar de '02_files' folder en maak daarin een nieuwe folder met als naam 'nnnn-LLL_' gevolgd door het volgnummer met voorloopnullen.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/21_FTK_Imager_disk-image-unfolded-export-files-make-dir.png)

***
## 3. Exporteren van de directory tree uit het door FTK gecreëerde image bestand

Selecteer het ISO bestand in de `Evidence tree`. Klik boven op het ISO bestand met de rechter muisknop en kies `Export directory listing`.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/22_FTK_Imager_export-directory-listing.png)

Kies als locatie dezelfde naar waar je de bestanden geëxporteerd hebt. Geef als naam 'nnnn-LLL_' gevolgd door het volgnummer met voorloopnullen gevolgd door '-DirTree'.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/23_FTK_Imager_export-directory-listing-location.png)

***
## 4. Overzicht van de door FTK Imager geproduceerde bestanden

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/24_FTK_Imager_inhoud-01_diskImages.png)

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/25_FTK_Imager_inhoud-02_files_nnn-LL_0001.png)

***
## 5. Exporteren van Sessions image bestand

Wanneer de informatiedrager meerdere sessies bevat kan het noodzakelijk zijn image bestanden te maken vanuit deze sessies ipv de root van de `Evidence tree`. Dit is omdat blijkt dat FTK Imager niet alle sessies integreert bij een normale creatie van een image bestand. Selecteer de sessie van dewelke je een image bestand wil maken. Klik met de rechter muisknop en kies `Export Logical Image (AD1)...`. Klik op `Add` en dan `volgende` om het Evidence Item Information dialoogvenster over te slaan. Wat volgt is hetzelfde zoals bij het maken van een image bestand vanuit de root van de `Evidence tree`. Let er dan wel op dat bij de benaming van bestanden en folders 'nnnn-LLL_0001' vervangen wordt door 'nnnn-LLL_0001_session-x'.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/30_FTK_Imager_export-logical-image-of-session.png)

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/31_FTK_Imager_export-logical-image-of-session-next-step.png)
***

## 6. Exporteren van Joliet (of HFS, UDF, ISO9660) image bestand

Wanneer de informatiedrager meerdere sessies bevat kan het noodzakelijk zijn image bestanden te maken vanuit bestandssystemen binnen deze sessies ipv de root van de `Evidence tree`. Dit is omdat blijkt dat FTK Imager niet alle sessies integreert bij een normale creatie van een ISO bestand. Selecteer het bestandssysteem van dewelke je een image bestand wil maken. Klik met de rechter muisknop en kies `Export Logical Image (AD1)...`. Klik op `Add` en dan `volgende` om het Evidence Item Information dialoogvenster over te slaan. Wat volgt is hetzelfde zoals bij het maken van een ISO bestand vanuit de root van de `Evidence tree`. Let er dan wel op dat bij de benaming van bestanden en folders 'nnnn-LLL_0001' vervangen wordt door 'nnnn-LLL_0001_session-x-Joliet'.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/32_FTK_Imager_export-logical-image-of-Joliet.png)

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/33_FTK_Imager_export-logical-image-of-Joliet-next-step.png)
***

# Handleiding FTK Imager voor gebruik met floppy's

## 1. Aanmaken van het image bestand

Ga naar **File -> Add Evidence Item**

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/34_FTK_Imager_add-evidence-item-floppy.png)

Kies `Logical Drive` en klik dan op `Volgende`.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/34_FTK_Imager_select-logical-drive-floppy.png)

Kies de drive met [FAT] als bestandensysteem.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/36_FTK_Imager_choose-drive-letter-floppy.png)

Als alles goed gaat verschijnt het onderstaande. We gaan onmiddellijk over tot het exporteren van het image van de floppy.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/37_FTK_Imager_evidence-tree-folded-floppy.png)

Klik op de root van de `Evidence Tree` met de rechter muisknop en kies **Export Disk Image**.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/38_FTK_Imager_export-disk-image-floppy.png)

Net zoals bij het exporteren van CD/DVD images verschijnt het `Create Image` dialoogvenster. Ook moeten de  aangeduide instellingen dezelfde zijn. Klik dan op `Add`.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/39_FTK_Imager_create-image-window-floppy.png)

Kies 'E01' als type image bestand dat moet aangemaakt worden.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/40_FTK_Imager_export-disk-image-destination-image-type-floppy.png)

Het dialoogvenster dat nu verschijnt slaan we over door op `Volgende` te klikken.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/41_FTK_Imager_export-disk-image-evidence-information-floppy.png)

Nu bepalen we de naam en de bestemming van het aan te maken image bestand. Die zijn dezelfde zoals bij het exporteren van het image bestand van CD's en DVD's. We volgen het stramien <archiefnummer>_<4 cijfer volgnummer met voorloopnullen> voor de bestandsnaam. Let op de instellingen. Klik dan op `Finish`.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/42_FTK_Imager_export-disk-image-destination-floppy.png)

Klik op `Start` om de aanmaak van het image bestand aan te vangen.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/43_FTK_Imager_create-image-window-ready-floppy.png)

Volg de aanmaak van het image bestand van de floppy disk.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/44_FTK_Imager_create-image-window-ripping-floppy.png)

Éenmaal de aanmaak van het image bestand voltooid is verschijnen 3 dialoogvensters. Deze mogen gesloten worden na eventuele inspectie van de 'Drive/Image Verify Results'.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/45_FTK_Imager_create-image-window-ripping-ready-floppy.png)

Hieronder een overzicht van de door FTK Image aangemaakte bestanden betreffende de floppy. Allen hebben ze .E01 als extensie.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/46_FTK_Imager_ISO-file-made-floppy.png)

***
## 2. Aanmaken van file hash lijstbestand en exporteren van bestanden uit de floppy disk

Klik op het kruisje links van de root van de `Evidence Tree` om de 'tree' uit te vouwen zodat men toegang heeft tot het bestandensysteem op de floppy. Klik met de rechter muisknop op het [FAT] bestandensysteem en kies **Export File Hash List**.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/47_FTK_Imager_export-hash-list-floppy.png)

De benaming van het file hash list bestand en haar bestemming zijn zoals bij het creëren van de file hash list bij CD's en DVD's. We volgen het stramien <archiefnummer>_<4 cijfer volgnummer met voorloopnullen>-hash. Klik op `Opslaan` om het file hash list bestand aan te maken en te bewaren.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/48_FTK_Imager_export-hash-list-name-floppy.png)

Nu gaan we de bestanden op de floppy exporteren en kopiëren. Klik hiervoor op de root van het [FAT] bestandensysteem op de floppy met de rechter muisknop en kies **Export Files...**.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/49_FTK_Imager_export-files-floppy.png)

Net zoals bij het kopiëren van bestanden uit CD's en DVD's wordt een map aangemaakt binnen de '02_files' map met als naam <archiefnummer>_<4 cijfer volgnummer met voorloopnullen>. Klik dan op `Ok` om het bewaren te voltooien.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/50_FTK_Imager_export-files-destination-floppy.png)

***
## 3. Aanmaken van bestand met daarop de mappenstructuur op de floppy (DirTree bestand)

Net zoals bij het capteren van CD's en DVD's maken we een DirTree bestand aan. Klik hiervoor met de rechter muisknop op de root van de `Evidence Tree` en kies **Export Directory Listing**.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/51_FTK_Imager_export-directory-listing-floppy.png)

Als benaming voor het DirTree bestand volgen we het <archiefnummer>_<4 cijfer volgnummer met voorloopnullen>-DirTree stramien. Weeral zoals bij CD's en DVD's is de bestemming van het DirTree bestand '02_folder/<archiefnummer>_<4 cijfer volgnummer met voorloopnullen>/'. Klik op `Opslaan` om het opslaan te voltooien.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/52_FTK_Imager_export-directory-listing-destination-floppy.png)

Het opslaan van het DirTree bestand is voltooid. We herbeginnen deze cyclus voor iedere floppy.

![FTK Imager disk image unfolded export files make dir](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/53_FTK_Imager_export-directory-listing-done-floppy.png)


***
***