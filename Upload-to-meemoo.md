# Docs
Meemoo documentation: https://developer.meemoo.be/docs/metadata/viaa/algemeen.html
# Mapping - general
meemoo to VAi mapping. Bare minimum of fields. Can be extended along the case.

| Metadataveld bij meemoo                 | Extra info over meemoo's metadataveld                                                                                                                                                                                                                                                 | Verplicht? | VAi - archief                | VAi  - object               | VAi - extern archief                   |
| --------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------- | ---------------------------- | ---------------------------- | -------------------------------------- |
| CP                                      | Naam van jullie organisatie                                                                                                                                                                                                                                                           | Ja         | Vlaams Architectuurinstituut | Vlaams Architectuurinstituut | Vlaams Architectuurinstituut           |
| dc_identifier_localid                   | De unieke ID van het item in jullie collectie(beheersysteem). Let op: deze ID moet hetzelfde zijn als de bestandsnaam zonder extensie! Bijvoorbeeld: indien je essence AV123.tiff heet, dient je metadatabestand AV123.xml te heten en moet deze metadatawaarde bjigevolg AV123 zijn. | Ja         | reference_code               | object_number                | reference_code                         |
| dc_title                                | De hoofdtitel van het item in jullie collectie.                                                                                                                                                                                                                                       | Ja         | title                        | title                        | title                                  |
| dc_description                          | Een korte beschrijving van het item in jullie collectie.                                                                                                                                                                                                                              | Ja         | content_remarks              | content_remarks              | content_remarks                        |
| dcterms_created                         | De datum waarop de inhoud van het item werd gecreëerd. Let op: deze waarde dient conform te zijn aan het Extended Date Time Format (EDTF). Bijvoorbeeld: jaar, maand en dag moeten als YYYY-MM-DD weergegeven worden.                                                                 | Ja         |                              |                              | {start_year}/{end_year}                |
| dc_identifier_localids_Inventarisnummer |                                                                                                                                                                                                                                                                                       |            | reference_code               |                              | external_reference_code                |
| dc_titles_alternatief                   | De titel van de serie waarvan jullie item deel uitmaakt. Let op: deze tag (dc_titles) bevat nog mogelijke sleutels. Zie hiervoor de documentatie.                                                                                                                                     | Nee        | other_title                  | other_title                  | title_fr                               |
| dc_titles_archief                       |                                                                                                                                                                                                                                                                                       |            | top_archive_value            | archive_value                | top_external_archive_full_record.title |
| dc_creators_Opdrachtgever               |                                                                                                                                                                                                                                                                                       |            | project_client               | project_client               | project_client                         |
| dc_rights_credit                        | Kennisgeving die bij jullie item moet verschijnen mbt. de eventuele credits.                                                                                                                                                                                                          | Nee        | copyright_creditline         | copyright_credit_line        | copyright_creditline                   |
| dc_rights_comment                       | Bijkomende informatie rond de auteursrechten en voorwaarden mbt. (her)gebruik van jullie item.                                                                                                                                                                                        | Nee        | copyright_statement          | copyright_statement          | copyright_statement                    |
# External archive

## Flow
* TIFFs ontvangen
* TIFFs hernoemen met het unit-id (mapping met het referentienummer van de bewaarinstelling)
* Filename check
* TIFFs converteren naar raadpleeg jpegs
* JSONs genereren voor upload in ABS
  * Linken met extern archief via het unit id
* Beelden en metadata opladen in de image module
* meemoo XML's genereren. Data komt uit twee bronnen
  * imagerecord (id)
  * extern archief (alle andere metadata)
* TIFF + XMLs opladen via FTP in meemoo

## Case: Archief Lucien De Roeck

```xml
<?xml version="1.0" encoding="UTF-8"?>
<VIAA xmlns:xs="http://www.w3.org/2001/XMLSchema" xmlns:dc="http://purl.org/dc/elements/1.1/" xmlns:dcterms="http://purl.org/dc/terms/"> <!--meemoo sidecar-->
	<CP>Vlaams Architectuurinstituut</CP>
	<CP_id>OR-jq0st8z</CP_id>
	<dc_title>Tekening GEBOUW 'Grote Markt Brussel' boek "LA GRAND' PLACE DE BRUXELLES"</dc_title>
        <dc_titles type="list">
		<Alternatief>Dessin BATIMENT 'Grand Place Bruxelles' livre "LA GRAND' PLACE DE BRUXELLES"</Alternatief>
                <Archief>Archief van Lucien De Roeck</Archief>
	</dc_titles>
	<dc_description>Tekst uit veld 'content_remarks'</dc_description>
	<dc_identifier_localid>unit-0006869_r_img-001</dc_identifier_localid>
	<dc_identifier_localids type="list">
		<Alternative_number>unit-0006869</Alternative_number>
                <Inventarisnummer>LDR-0154-0060</Inventarisnummer>
	</dc_identifier_localids>
	<dcterms_created>1950/1950<dcterms_created>
        <dc_creators type="list">
		<Opdrachtgever>imprimerie SNOECK-DUCAJU & FILS, GAND</Opdrachtgever>
	</dc_creators>
        <dc_rights_credit>(c) Fonds Lucien De Roeck, www.lucienderoeck.be</dc_rights_credit>
	<dc_rights_comment>Tekst uit veld 'copyright_statement'</dc_rights_comment>
</VIAA>
```