# De elementen van de bestandsnaam

Iedere bestandsnaam is steeds een combinatie van verschillende elementen. Deze worden ALTIJD van elkaar gescheiden met een underscore (`_`), m.u.v. de extensie achteraan. Hieronder volgt een overzicht van welke elementen kunnen worden gebruikt, in welke volgorde ze moeten worden gebruikt en welke elementen verplicht zijn en welke niet.

Een bestandsnaam waarbij alle elementen gebruikt zijn, ziet eruit als volgt:

_Voor masters:_

`[Referentienummer]_[con-tag]_[img-tag]_[pagina-tag]_[shot-tag]_M.[extensie]`

_Voor afgeleiden:_

`[Referentienummer]_[con-tag]_[img-tag]_[pagina-tag]_[crop-tag]_B.[extensie]`

_Voor werkfoto's:_

`[Referentienummer]_[con-tag]_[img-tag]_[pagina-tag]_W.[extensie]`

## VERPLICHT: Referentienummer
Het referentienummer geeft aan welk item de reproductie voorstelt. Op deze manier kunnen wij snel een bestand linken aan een beschrijving in het ABS.

Regels:
* Is ALTIJD de start van de bestandsnaam
* Voor **objecten** is het referentienummer steeds een combinatie van objectnummer + `_` + `archiefnummer`
  * Bv. `obj-0000185_0016-ENG`
* Voor **archieven** is het referentienummer steeds het referentienummer zoals dit staat in het ABS, waarbij:
  * `BE/653717/` wegvalt,
  * De `/` tussen het archiefnummer en het nummer van het archiefbestanddeel wordt veranderd in een `_`,
  * Bv. `BE/653717/0027-JR/0007` wordt `0027-JR_0007`.

## OPTIONEEL: Tag 'con'
De tag `con` voeg je aan de bestandsnaam toe wanneer je naast de verwijzing naar het archiefbestanddeel ook wilt aangeven uit welke container het origineel komt. Dit doe je bij erg grote archiefbestanddelen, waarbij er enkel een nadere ontsluiting is op containerniveau, bv. een diacollectie, waarbij iedere diahouder een container is.

Regels:
* Komt meteen achter het referentienummer
* De waarde kan variëren, afhankelijk van de stijl van containernummers. Zorg voor voorloopnullen zodat containers in volgorde worden gesorteerd.
* Wordt niet gebruikt voor objecten

Bijvoorbeeld:
* `0027-JR_0007_con-001_img-009_B.tif`
* `0027-JR_0007_con-002_img-001_B.tif`

Ander voorbeeld:
* `0027-JR_0007_con-sd01_img-009_B.tif`
* `0027-JR_0007_con-sd02_img-001_B.tif`

## VERPLICHT: Tag 'img'
De tag `img` voeg je altijd toe aan de bestandsnaam. De tag wordt gebruikt om verschillende reproducties van hetzelfde item aan te geven. (Bv. drie reproducties van dezelfde maquette uit een andere hoek, bv. tien foto's van 10 tekeningen in een tekeningenmap).

Regels:
* Komt meteen achter het referentienummer, tenzij...
* ... er een `con`-tag aanwezig is. in dat geval komt de `img`-tag meteen achter de `con`-tag.

## CONDITIONEEL: Paginatag (r/v)
De tag `r` of `v` wordt toegepast bij 2D-materiaal waarbij zowel de voor- als achterkant wordt gedigitaliseerd. (Bv. een foto met een opschrift op de achterkant):
* `r` staat voor 'recto', de voorkant van het document 
* `v` staat voor 'verso', de achterkant van het document

Regels:
* Komt altijd meteen na de `img`-tag

Bijvoorbeeld:
* `0027-JR_0007_img-001_r_B.tif`
* `0027-JR_0007_img-001_v_B.tif`

## CONDITIONEEL: Tag 'shot'
De tag `shot` wordt enkel toegepast bij Masterbestanden (zie onder bij Eindtags). Via deze tag wordt een onderscheid gemaakt tussen verschillende opnames die later aaneen worden gestitched tot één reproductie.

**!!!Merk op het verschil met de `img`-tag!!!** Een `img`-tag maakt een onderscheid tussen verschillende reproducties. Een `shot`-tag maakt een onderscheid tussen verschillende opnamen die later samen worden gevoegd tot één reproductie. Daarom kan de `shot`-tag enkel gebruikt worden voor Masters.

Regels:
* Komt altijd meteen voor de eindtag
* Kan enkel worden gebruikt bij Masterbestanden (met eindtag `M`)

Bijvoorbeeld:

* `obj-0002359_0016-ENG_img-001_shot-001_M.tif`
* `obj-0002359_0016-ENG_img-001_shot-002_M.tif`

## CONDITIONEEL: Tag 'crop'
De tag `crop` wordt enkel toegepast bij bewerkte bestanden (zie onder bij Eindtags). Ze is het omgekeerde van de `shot`-tag. Via deze tag wordt een onderscheid gemaakt tussen verschillende bewerkte bestanden die voortkomen uit dezelfde master, na een cropping operatie. Verschillende B's met een `crop`-tag hebben dus één master.

Het wordt voornamelijk gebruikt bij materiaal als bv. fotoalbums, waarbij de volledige pagina van de foto de master betekent, maar waaruit dan ook nog eens iedere foto apart wordt gecropt. 

**!!!Merk op het verschil met de `img`-tag!!!** Een `img`-tag maakt een onderscheid tussen verschillende reproducties. Een `crop`-tag maakt een onderscheid tussen verschillende NIEUWE beelden die worden gemaakt uit een bestaand beeld. Het gaat hier dus altijd om een bewerking en daarom kan de `crop`-tag enkel gebruikt worden voor Bewerkte beelden.

Regels:
* Komt altijd meteen voor de eindtag
* Kan enkel worden gebruikt bij bewerkte bestanden (met eindtag `B`)

Bijvoorbeeld:

* `obj-0002359_0016-ENG_img-001_crop-001_B.tif`
* `obj-0002359_0016-ENG_img-001_crop-002_B.tif`

## VERPLICHT: Eindtags (M/B/W)
Voor de bestandsnamen van digitale reproducties maakt het VAi gebruik van drie codes:
* `M`: Staat voor Master. Een bestand met M betekent dat het gaat om de beelden zoals ze uit de scanner of het fototoestel komen, zonder bewerking
* `B`: Staat voor Bewerkt. Een bestand met B betekent dat het beeld is bewerkt (bv. rechtgezet, gecropt etc.)
* `W`: Staat voor Werkfoto. Een bestand met W betekent dat het beeld is gemaakt als werkfoto. Het is niet gemaakt binnen een gecontroleerde flow en heeft geen Master of Bewerking.

# Automatische controle van de bestandsnaam

Er is een pythonscript `check_filenames` ontwikkeld dat de bestandsnamen vormelijk controleer. Per bestand wordt volgend grapport gecreëerd:

```json
{
            "no_unknown_tag_stat": true,
            "img_tag_stat": true,
            "end_tag_stat": true,
            "con_tag_order": null,
            "shot_tag_order": null,
            "shot_is_master": null,
            "crop_tag_order": null,
            "crop_is_deriv": null,
            "crop_shot_exclusive": true,
            "page_tag_order": null,
            "archive_code_stat": true,
            "object_number_stat": true,
            "archive_file_code_stat": null,
            "no_errors_status": true,
            "error_arguments": [],
            "filename": "obj-0002416_0016-ENG_img-001_M.tif"
        }
```

Volgende waarden kunnen worden gegeven:
* True: test geslaagd op dit criterium
* False: test niet geslaagd op dit criterium
* null: criterium is niet relevant (None in Python)

Uitleg per argument

* `no_unknown_tag_stat`: Controleert of er geen elementen aanwezig zijn die niet aan de regels voldoen.
* `img_tag_stat`: Controleert of de image tag aanwezig is
* `end_tag_stat`: Controleert of de end tag aanwezig is en tevens of dit het laatste element is
* `con_tag_order`: Controleert of de con tag voor de img-tag staat
* `shot_tag_order`: Controleert of de shot tag de voorlaatste tag is
* `shot_is_master`: Controleert of de end tag in aanwezigheid van een shot tag ook een M is,
* `crop_tag_order`: Controleert of de crop-tag de voorlaatste tag is,
* `crop_is_deriv`: Controleert of de end tag in aanwezigheid van een crop tag ook een B is,
* `crop_shot_exclusive`: Controleert of shot en crop tags niet gelijktijdig aanwezig zijn in hetzelfde bestand,
* `page_tag_order`: Controleert of de pagina tag vlak na de img tag komt
* `archive_code_stat`: Controleert of de archiefcode aanwezig en correct is
* `object_number_stat`: Controleert of het objectnummer aanwezig en correct is (voor objecten)
* `archive_file_code_stat`: Controleert of het bestanddeelnummer aanwezig en correct is (voor archieven)
* `no_errors_status`: Algehele status. Als één criterium fout geeft, wordt dat hier aangeduid
* `error_arguments`: Lijst op op welke criteria een foutmelding wordt gegeven
* `filename`: Geeft de filename van het bestand waarover dit rapport gaat