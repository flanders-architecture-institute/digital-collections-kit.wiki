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

Een minimaal voorbeeld van een JSON-bestand met enkel de verplichte velden (archive_id kan vervangen worden door object_id)
Al deze velden worden automatisch ingevuld door het Jupy-script a.h.v. de bestandsnaam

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
Een uitgebreid JSON-bestand inclusief AI-metadata kan er uit zien als volgt:
* Relatie 206 zijn de labels
* Relatie 207 zijn de documenttypes

```json
{
    "node_id": 1,
    "record": {
        "name": "0098-DE_0154_001_img-001_M",
        "thesaurus_media_type_id": 1,
        "thesaurus_image_status_id": 2,
        "publication_online": 1,
        "archive_id": "BE/653717/0098-DE/0154",
        "top_archive_id": "BE/653717/0098-DE",
        "privacy_sensitive": 0,
        "copyright_type_id": "1",
        "privacy_reviewer": "Naam van een VAi-medewerker, bv. Tuur Architec"
    },
    "relationships": {
        "206": [
            {
                "target_id": "10",
                "tagging_tool": "Google Vision",
                "tagging_date_iso": "2022-04-20T17:07:17.318",
                "tagging_tool_output": "{ \"type\" : \"Dataset\", \"value\" : { \"mid\" : \"/m/07j7r\", \"description\" : \"Tree\", \"score\" : 0.83950263, \"topicality\" : 0.83950263 }, \"format\" : \"application/json\"}",
                "tagging_confidence_level": 0.83950263
            },
            {
                "target_id": "32",
                "tagging_tool": "Google Vision",
                "tagging_date_iso": "2022-04-20T17:07:17.318",
                "tagging_tool_output": "{ \"type\" : \"Dataset\", \"value\" : { \"mid\" : \"/m/08t9c_\", \"description\" : \"Grass\", \"score\" : 0.848124, \"topicality\" : 0.848124 }, \"format\" : \"application/json\"}",
                "tagging_confidence_level": 0.848124
            },
            {
                "target_id": "35",
                "tagging_tool": "Google Vision",
                "tagging_date_iso": "2022-04-20T17:07:17.318",
                "tagging_tool_output": "{ \"type\" : \"Dataset\", \"value\" : { \"mid\" : \"/m/09qqq\", \"description\" : \"Wall\", \"score\" : 0.82028896, \"topicality\" : 0.82028896 }, \"format\" : \"application/json\"}",
                "tagging_confidence_level": 0.82028896
            },
            {
                "target_id": "48",
                "tagging_tool": "Google Vision",
                "tagging_date_iso": "2022-04-20T17:07:17.318",
                "tagging_tool_output": "{ \"type\" : \"Dataset\", \"value\" : { \"mid\" : \"/m/03d28y3\", \"description\" : \"Natural landscape\", \"score\" : 0.84556484, \"topicality\" : 0.84556484 }, \"format\" : \"application/json\"}",
                "tagging_confidence_level": 0.84556484
            },
            {
                "target_id": "7",
                "tagging_tool": "Google Vision",
                "tagging_date_iso": "2022-04-20T17:07:17.318",
                "tagging_tool_output": "{ \"type\" : \"Dataset\", \"value\" : { \"mid\" : \"/m/05s2s\", \"description\" : \"Plant\", \"score\" : 0.9358031, \"topicality\" : 0.9358031 }, \"format\" : \"application/json\"}",
                "tagging_confidence_level": 0.9358031
            },
            {
                "target_id": "86",
                "tagging_tool": "Google Vision",
                "tagging_date_iso": "2022-04-20T17:07:17.318",
                "tagging_tool_output": "{ \"type\" : \"Dataset\", \"value\" : { \"mid\" : \"/m/05h0n\", \"description\" : \"Nature\", \"score\" : 0.9008804, \"topicality\" : 0.9008804 }, \"format\" : \"application/json\"}",
                "tagging_confidence_level": 0.9008804
            }
        ],
        "207": [
            {
                "target_id": "4",
                "tagging_tool": "Clarifai",
                "tagging_date_iso": "2022-06-30T08:23:52.877",
                "tagging_tool_output": "{ \"type\" : \"Dataset\", \"value\" : [ { \"id\" : \"foto_kleur\", \"name\" : \"foto_kleur\", \"value\" : 0.99831635, \"app_id\" : \"VAi_types\" }, { \"id\" : \"foto_zw\", \"name\" : \"foto_zw\", \"value\" : 0.039761752, \"app_id\" : \"VAi_types\" }, { \"id\" : \"tekening\", \"name\" : \"tekening\", \"value\" : 0.009986967, \"app_id\" : \"VAi_types\" }, { \"id\" : \"tekstdocument\", \"name\" : \"tekstdocument\", \"value\" : 0.00019690394, \"app_id\" : \"VAi_types\" }, { \"id\" : \"bouwtekening\", \"name\" : \"bouwtekening\", \"value\" : 0.00000023788711, \"app_id\" : \"VAi_types\" } ], \"format\" : \"application/json\"}",
                "tagging_confidence_level": 0.99831635
            }
        ]
    }
}
```
## De objectmetadata genereren met Jupy Notebook

Het Jupyter Notebook 'VAi_ABS_image' accepteert metadata uit **drie bronnen** om de JSONs te genereren:
1. Verplichte metadata uit de bestandsnaam (standaard)
1. Niet-verplichte metadata die voor de gehele batch hetzelfde zijn rechtstreeks meegegeven in het Jupyterscripit
1. Niet-verplichte metadata die verschillen per bestand via een Excellijst

NOOT: Het meegeven van relaties en AI-tags valt buiten de scope van deze handleiding. Deze JSONs worden automatisch gegenereerd uit de applicatie ontwikkeld tijdens het project [Van de lichtbak af](https://www.projectcest.be/wiki/Publicatie:Digitalisering_en_automatische_beeldherkenning_voor_de_diacollecties_van_het_Vlaams_Architectuurinstituut).