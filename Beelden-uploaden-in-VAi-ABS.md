Beelden kunnen in het ABS worden opgeladen in de [image module](https://vai.qi-cms.com/content/edit/node_id/1/type_id/197/).

Dit loopt in vier stappen:
1. Controleren of de beelden VOLLEDIG zijn en dat de BESTANDSNAMEN correct zijn toegekend (Nog geen logica toegevoegd in Jupyter Notebook)
1. De beelden resizen en transcoderen naar sRGB JPEG via Jupyter Notebook 'VAi_ABS_images'
1. JSON-metadata genereren bij de beelden via Jupyter Notebook 'VAi_ABS_images'
1. Beelden en metadata uploaden via FTP

# Volledigheid en bestandsnamen

Het Jupyter Noteboek 'VAi_ABS_images' maakt automatisch verplichte metadata aan met behulp van elementen in de bestandsnaam. De bestandsnaam dient correct te zijn opgesteld volgens de **interne VAi regels** voor bestandsnamen.

# Beelden resizen en transcoderen

We laden geen TIFFs op in het ABS. TIFFs zijn te zwaar voor het internetverkeer en nemen nodeloos serverruimte in van onze ABS-instantie. Als gulden middenweg tussen kleine bestandsgrootte en voldoende kwaliteit kiezen we voor volgende criteria:
* Bestandsformaat JPEG (met compressie)
* JPEG-compressie, kwaliteit 90
* Afmetingen:
  * Foto's, tekstdocumenten...: Afbeelding past in een box van 2000 x 2000 pixels
  * Bouwtekeningen: Afbeelding past in een box van 4000 x 4000 pixels
  * Bij gemixt materiaal kies je voor 4000 x 4000 pixels

Beelden resizen en transcoderen kan op twee manieren:
* Aanbevolen manier: Kies het Jupy Notebook 'VAi_ABS_images'. Dit veronderstelt het installeren van [Imagemagick](https://imagemagick.org/index.php)
* Alternatieve, meer flexibele manier: Werk met software Adobe Lightroom of XnView.

# JSON-metadata genereren
Wanneer je bestanden oplaadt in ABS, moet je een pakket metadata meesturen. Deze metadata zullen terechtkomen in de beschrijvende velden van de image-module, met het beeld eraan gekoppeld.

## Structuur van de metadata

Het ABS accepteert beelden met in dezelfde map een bijbehorend JSON-bestand dat dezelfde naam heeft:

```
0082-GB_0230_001_img-004_M.jpg
0082-GB_0230_001_img-004_M.json
0082-GB_0252_001_img-034_M.jpg
0082-GB_0252_001_img-034_M.json
0082-GB_0260_017_img-031_M.jpg
0082-GB_0260_017_img-031_M.json
```
De JSON-bestanden volgen de syntax van de [Qi-API](https://vai.qi-cms.com/api) voor het posten of updaten van informatie, met drie uitzonderingen:
* `object_id` accepteert de waarde van het veld `object_number` en niet `id`
* `archive_id` accepteert de waarde van het veld `reference_code` en niet `id`
* `top_archive_id` accepteert de waarde van het veld `reference_code` en niet `id`

Een minimaal voorbeeld van een JSON-bestand met enkel de verplichte velden (archive_id kan vervangen worden door object_id):

```json
{
    "node_id": 1,
    "record": {
        "name": "0082-GB_0230_001_img-004_M",
        "thesaurus_media_type_id": 1,
        "thesaurus_image_status_id": 1,
        "archive_id": "BE/653717/0082-GB/0230",
        "top_archive_id": "BE/653717/0082-GB"
    }
}
```
Al deze velden worden automatisch ingevuld door het Jupy-script a.h.v. de bestandsnaam