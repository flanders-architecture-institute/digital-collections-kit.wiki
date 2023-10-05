Beelden kunnen in het ABS worden opgeladen in de [image module](https://vai.qi-cms.com/content/edit/node_id/1/type_id/197/).

Dit loopt in vier stappen:
1. Controleren of de beelden VOLLEDIG zijn en dat de BESTANDSNAMEN correct zijn toegekend (Nog geen logica toegevoegd in Jupyter Notebook)
1. De beelden resizen en transcoderen naar sRGB JPEG via Jupyter Notebook 'VAi_ABS_images'
1. JSON-metadata genereren bij de beelden via Jupyter Notebook 'VAi_ABS_images'
1. Beelden en metadata uploaden via FTP

# Volledigheid en bestandsnamen

Het Jupyter Notebook 'abs-op_image_uploader' maakt automatisch verplichte metadata aan met behulp van elementen in de bestandsnaam. De bestandsnaam dient correct te zijn opgesteld volgens de [interne VAi regels](https://github.com/flanders-architecture-institute/digital-collections-kit/wiki/Digitaliseren---Codes-voor-bestandsnamen) voor bestandsnamen.

# Beelden resizen en transcoderen

We laden geen TIFFs op in het ABS. TIFFs zijn te zwaar voor het internetverkeer en nemen nodeloos serverruimte in van onze ABS-instantie. Als gulden middenweg tussen kleine bestandsgrootte en voldoende kwaliteit kiezen we voor volgende criteria:
* Bestandsformaat JPEG (met compressie)
* JPEG-compressie, kwaliteit 90
* Afmetingen:
  * Foto's, tekstdocumenten...: Afbeelding past in een box van 2000 x 2000 pixels
  * Bouwtekeningen: Afbeelding past in een box van 4000 x 4000 pixels
  * Bij gemixt materiaal kies je voor 4000 x 4000 pixels

Beelden resizen en transcoderen kan op twee manieren:
* Aanbevolen manier: Kies het Jupy Notebook 'abs-op_image_uploader'. Dit veronderstelt het installeren van [Imagemagick](https://imagemagick.org/index.php)
* Alternatieve manier met meer flexibiliteit: Werk met software Adobe Lightroom of XnView.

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

**Metadata uit bestandsnaam**
Dit spreekt voor zich. Controleer altijd de bestandsnamen vooraf

**Metadata die uniek zijn doorheen de hele batch**
Deze geef je mee aan de hand van een python dictionary in het script. Bedien je van het sjabloon in het Notebook, of raadpleeg de JSON-output voor images van de Qi-API.
De dictionary wordt toegekend aan de variabele `metadata_dict`

**Metadata die verschillen per bestand**
Voeg deze toe in een Excel-file. De Excel-file heeft twee vereisten:
1. De naam van de kolommen zijn identiek aan de naam van de velden in de Qi-API
1. De eerste kolom heeft de waarde 'name', die overeenkomt met de bestandsnaam minus de extensie.

In de variabele `metadata_excel_path` noteer je het path naar je Excelfile

```python
metadata_dict = {
    "privacy_sensitive" : 0,
    "privacy_reviewer" : "Wim Lowet",
    "publication_online" : 1,
    "creator" : "Art-Photo/PHIA cv",
    "creation_date" : "2020-07-15",
    "artwork_creator" : "T.O.P. office/Luc Deleu",
    "copyright_type_id" : 1,
    "copyright_credit_line" : "(c) Sabam for T.O.P. Office / Luc Deleu, courtesy of Flanders Architecture institute",
    "access_conditions_id" : 1,
    "access_conditions" : "Het VAi heeft enkel de gedigitaliseerde tekening in de collectie. Om het origineel in te kijken dient contact opgenomen te worden met T.O.P. office."
        }
metadata_excel_path = r'C:\Users\Wim Lo\Downloads\20230314_metadata.xlsx'
```

# Beelden en metadata uploaden via FTP

KeepThinking heeft voor het VAi een FTP server opgezet om beelden te uploaden:
* We laden beelden samen met metadata op naar de FTP-server via [FileZilla](https://filezilla-project.org/) (Bij voorkeur) of [WinSCP](https://winscp.net/eng/download.php)
* Een tool controleert elk uur of er nieuwe bestanden op de FTP-server staan en importeert vervolgens beelden en metadata in ABS

## Regels
Rule number one: **Wees voorzichtig!!** Afbeeldingen en metadata die je meestuurt over de FTP worden AUTOMATISCH goedgekeurd.
1. Stuur altijd eerst een steekproef van 5 bestandjes mee, gezond verspreid over de hele batch
1. Laat de JSONs en beelden altijd een tijdje als archief staan. Als er fouten zijn, is het mogelijk om aanpassingen te doen en opnieuw uploads te doen
1. Het is mogelijk om foute records te deleten, maar dat doe je liever niet

_(Approval flow is niet geïmplementeerd, omdat we dan een zwaardere machine moeten nemen)_

**Flow**
* Alle uploads worden automatisch goedgekeurd
* De beelden worden opgeslagen in een afbeeldingsmap in VAi ABS. Onder leer je hoe je kunt bepalen welke map dit moet zijn.
* De beelden worden gekoppeld aan een image record dat wordt aangemaakt op basis van het meegegeven JSON-bestand
* Het is ook mogelijk enkel JSON-bestanden op te laden. Die wijzigen in bulk de image-records
* Het is niet mogelijk om relaties aan te passen via de importer. Je kunt enkel relaties toevoegen. Relaties aanpassen of verwijderen moet via GUI of API
* Een trail van wijzigingen via de importer wordt aangelegd in de vorm van pakketten. Je vindt die via het image record, maar je vindt alle pakketten ook terug op https://vai.qi-cms.com/package/edit/type_id/197/folder_id/1

**Afspraken:**
* Het veld `name` is van centraal belang. Dit wordt door het ABS gebruikt om het beeld aan het image record te linken
  * Voor afbeeldingen kijkt de importer naar de bestandsnaam, minus de extensie
  * Voor de JSONs kijkt de importer naar de waarde van het veld `name`
* Als er in ABS al een image record is met veld `name` met dezelfde waarde, dan wordt dit record geüpdatet.
  * Zoals met de API worden enkel die velden geüpdatet die meegestuurd worden. De overige velden blijven ongewijzigd
  * Als er ook een afbeelding wordt meegestuurd, dan zal de afbeelding in VAi ABS worden vervangen
* Als een afbeelding wordt geüpload zonder JSON-record, dan zal de importer het beeld weigeren.
  * Het beeld komt in de folder `failed`

## Authenticatie
[Toegang tot de FTP server (privaat)](https://github.com/flanders-architecture-institute/vai_abs/blob/main/docu/Qi_image_uploader_FTP_authenticaton.md)

## Gebruik
In Filezilla zie je links de mappen en bestanden van jouw computer (Lokale site) en rechts de mappen en bestanden op de FTP (Externe site). Twee mappen zijn van belang:
* media-live: Laadt beelden op naar de LIVE omgeving van het ABS
* media-staging: Laadt beelden op naar de STAGING omgeving van het ABS

(media-dev werd gebruikt tijdens ontwikkeling. Van de andere mappen en bestanden blijf je af)

<img width="448" alt="image" src="https://github.com/flanders-architecture-institute/digital-collections-kit/assets/47601554/fd7fad10-6302-4a5f-b0dd-7d139923df59">

In 'media-live' maak je een folder aan waarin je vervolgens de bestanden samen met de JSONs oplaadt. Deze folder moet dezelfde naam hebben als het id van de media folder in VAi ABS. Het id vind je in de URL van de betreffende folder. Meestal gaat het om de folder [VAI-PUBLIC](https://vai.qi-cms.com/media_library/edit/version_id/1/group_id/1/type/image/folder_id/11/), deze heeft id 11.

<img width="416" alt="image" src="https://github.com/flanders-architecture-institute/digital-collections-kit/assets/47601554/57c7785c-ace7-4454-8a2c-3c19f6f16f4d">

* Browse naar de map '11' (Bij 'Externe site:' staat `/home/vaisftp/media-live/11`)
* Browse naar de bestanden op je lokale computer, selecteer jpegs en jsons
* Rechter muisknop,  klik op uploaden
* Alle bestanden worden geüpload naar '11'
* Bij de start van een nieuw uur worden de bestanden binnen het ABS verwerkt. De metadata kunnen al in Qi zitten, maar het is mogelijk dat ze nog niet meteen verschijnen in zoekresultaten. Dat komt omdat ze nog moeten worden geïndexeerd door de zoekmachine. Afhankelijk van de hoeveelheid dat dit zelfs enkele dagen duren.
* CONTROLEER (Gefaalde bestanden komen overigens onder `/home/vaisftp/media-live/failed` en de digitaal strateeg krijgt een e-mailmelding)