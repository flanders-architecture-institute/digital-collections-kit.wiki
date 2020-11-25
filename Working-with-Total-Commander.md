# Multi Rename tool
Met de multi rename tool kun je bestandsnamen scriptgewijs in batch veranderen.

## Volledige handleiding
https://www.ghisler.ch/wiki/index.php/Multi-rename_tool

## Standaard operaties
To do (of test gewoon uit)

### Een suffix toevoegen
Voeg het suffix toe aan de bestandsnaam. Bv. een eindtag toevoegen aan bestandsnamen.

![](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/totalcommander_multirename_add-suffix.PNG)

## Advanced: Multi rename met Regex (regular expressions)
Goede how to: https://helgeklein.com/blog/2019/03/renaming-multiple-files-with-regular-expressions-in-total-commander/

Plaats de regex tussen haakjes. Vervolgens kun je de regex match in de hernoeming terughalen via de parameters met $.

Hieronder voorbeeld van hernoeming van gedigitaliseerde bestanden van Van Laere.

Binnen de bestandsnaam wordt gezocht op `0189-VLA_(\d{4})_([rv])_img-(\d{3})`.
* De laatste vier nummers van het referentienummer is de eerste regex: `(\d{4})` = vier getallen
* r of v is de tweede regex: `([rv])` = één keer r of v
* Het nummer van het image is de derde regex: `(\d{3})` = drie getallen

Vervolgens kun je alles wat met de regex matcht in een andere plaats zetten. De nieuwe bestandsnaam is:
`0189-VLA_$1_img-$3_$2`
* $1 is de waarde van regex 1
* $2 is de waarde van regex 2
* $3 is de waarde van regex 3

![](https://github.com/flanders-architecture-institute/digital-collections-kit/blob/master/doc/images/totalcommander_multi-rename_regex.png)