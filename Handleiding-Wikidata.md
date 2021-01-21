# Wikidata
* Algemene handleiding voor queries: https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial
* Handleiding om te query'en naar qualifiers, references en ranks: https://en.wikibooks.org/wiki/SPARQL/WIKIDATA_Qualifiers,_References_and_Ranks
* Algemene handleiding Quick Statements: https://www.wikidata.org/wiki/Help:QuickStatements
* Determinatiemethoden voor copyright status: https://www.wikidata.org/wiki/Help:Copyrights/Copyright_determination_method
* Data cleanen: Zie [[Tips for Open Refine|Tips for Open Refine]]

# Voorbeelden van gebruik
## Handige query service voor beheer collectiedata
Door collectiedata op te laden in Wikidata kan gebruik worden gemaakt van de Wikidata query service om beheersacties te doen op je collectie.

### Copyright status verweesde werken

Alle objecten in onze collectie:
* zonder bekende vervaardiger
* optioneel met datum
* optioneel met copyright status toegekend

Doel query:
* copyright status controleren van verweesde werken

```
SELECT ?tekening ?tekeningLabel ?archiefLabel ?copyrightLabel ?starttime ?creator ?creatorLabel
WHERE { 
  ?tekening wdt:P195 wd:Q77201544 .
  ?tekening wdt:P361 ?archief .
  OPTIONAL {?tekening wdt:P6216 ?copyright .}
  OPTIONAL {?tekening wdt:P580 ?starttime .}
  FILTER NOT EXISTS {?tekening wdt:P170 ?creator .}
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],nl,en". }
}
ORDER BY ?starttime
```

### Copyright status van werken waarvan de auteur bekend is
Alle objecten in onze collectie,
* met een bekende vervaardiger
* optioneel met datum
* optioneel met copyright status toegekend
* optioneel met overlijdensdatum van de vervaardiger

Doel query:
* copyright status controleren van werken waarvan de auteur bekend is

```
# You can add 'FILTER(?dateofdeath < "1950-01-01"^^xsd:dateTime)' to only show authors died before a date

SELECT ?tekening ?tekeningLabel ?archiefLabel ?creator ?creatorLabel ?starttime ?dateofdeath ?copyrightLabel
WHERE { 
  ?tekening wdt:P195 wd:Q77201544 .
  ?tekening wdt:P361 ?archief .
  ?tekening wdt:P170 ?creator .
  OPTIONAL {?tekening wdt:P6216 ?copyright .}
  OPTIONAL {?tekening wdt:P580 ?starttime .}
  OPTIONAL {?creator wdt:P570 ?dateofdeath .} 
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],nl,en". } # If there is Dutch text, give me the Dutch text. If there is no Dutch text, give me the English text
}
ORDER BY ?starttime
```
## Data klaarzetten om later te koppelen aan beelden
Door data op te laden in Wikidata is het in een latere fase een fluitje van een cent om deze te koppelen aan afbeeldingen die je oplaadt in Wikimedia Commons

### Collectieobjecten met gekoppelde beelden

Alle beelden uit de collectie van het Vlaams Architectuurinstituut,
* Met een bekende vervaardiger
* Het type object
* Geboorte- en overlijdensdatum van de vervaardiger
* Het ODIS-ID van de vervaardiger

```
#defaultView:ImageGrid
SELECT ?object ?objectLabel ?instanceLabel ?archcreator ?archcreatorLabel ?geboortedatum ?overlijdensdatum ?odisid ?pic
WHERE { 
  ?object wdt:P31 ?instance .
  ?object wdt:P170 ?archcreator .
  ?object wdt:P195 wd:Q77201544 .
  ?object wdt:P18 ?pic .
  OPTIONAL {?object wdt:P6216 ?copy .}
  OPTIONAL {?archcreator wdt:P569 ?geboortedatum .} 
  OPTIONAL {?archcreator wdt:P570 ?overlijdensdatum .} 
  OPTIONAL {?archcreator wdt:P2372 ?odisid .}
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],nl,en". } # If there is Dutch text, give me the Dutch text. If there is no Dutch text, give me the English text
}
```
## Koppelingen met andere databases
Wikidata bevat massa's koppelingen met andere databanken door het verzamelen van externe identifiers.

### Koppelingen voor actoren

Query naar alle actoren:
* Werkzaam in het domein architectuur
* Met hun ODIS-ID
* Eventueel met een VIAF-ID
* Eventueel met een Inventaris Onroerend Erfgoed ID
* Eventueel met een RKD-artists ID

Doel query:
* De collectiedatabank verrijken met ID's van andere authority databanken

```
SELECT ?actor ?actorLabel ?odis ?foih ?viaf ?rkd
WHERE {
  ?actor wdt:P2372 ?odis.
  ?actor wdt:P101 wd:Q12271 .
  OPTIONAL {?actor wdt:P4206 ?foih .}
  OPTIONAL {?actor wdt:P214 ?viaf .}
  OPTIONAL {?actor wdt:P650 ?rkd .}
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],nl,en". } # If there is Dutch text, give me the Dutch text. If there is no Dutch text, give me the English text
}
```

### Koppelingen voor collectieobjecten

Query naar alle collectieobjecten,
* in de collectie VAi
* Met een productietechniek toegekend
* Geef ook het objecttype
* Eventueel met het AAT-nummer van die techniek
* Eventueel met het Iconclass notation van die techniek

Doel query:
* De collectiedatabank verrijken met ID's van thesauri 
```
SELECT ?object ?objectLabel ?instance ?instanceLabel ?techniek ?techniekLabel ?aat ?iconclass
WHERE {
  ?object wdt:P31 ?instance .
  ?object wdt:P2079 ?techniek .
  ?object wdt:P170 ?archcreator .
  ?object wdt:P195 wd:Q77201544 .
  OPTIONAL {?techniek wdt:P1014 ?aat .}
  OPTIONAL {?techniek wdt:P1256 ?iconclass .}
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],nl,en". } # If there is Dutch text, give me the Dutch text. If there is no Dutch text, give me the English text
}
```
Een beetje dezelfde vraag, maar dan enkel gefocust op de productietechniek:

```
SELECT DISTINCT ?techniek ?techniekLabel ?aat ?iconclass
WHERE {
  ?techniek wdt:P1014 ?aat .
  ?object wdt:P2079 ?techniek .
  ?object wdt:P195 wd:Q77201544 .
  OPTIONAL {?techniek wdt:P1256  ?iconclass}
  SERVICE wikibase:label { bd:serviceParam wikibase:language "nl, en". } # If there is Dutch text, give me the Dutch text. If there is no Dutch text, give me the English text
}
```

## Instant vertaling
De hele wereld werkt mee aan Wikidata. Eenzelfde concept krijgt meerdere taalvarianten.

Liever Frans?: `SERVICE wikibase:label { bd:serviceParam wikibase:language "fr". }`

Liever Italiaans?: `SERVICE wikibase:label { bd:serviceParam wikibase:language "it". }`

Liever Arabisch?: `SERVICE wikibase:label { bd:serviceParam wikibase:language "ar". }`

## Alternatieve toegangen op jouw collectiedatabank

Dit kan door een veld te voorzien met de persistente URI naar alle info op onze website.
Alle tekeningen van Engetrim

```
SELECT ?archive ?archiveLabel ?archiveDescription ?reference
WHERE {
  ?archive p:P361 ?statement.
  ?statement ps:P361 wd:Q77201056 .
  ?statement prov:wasDerivedFrom ?refnode.
  ?refnode   pr:P854 ?reference.
  MINUS {?archive wdt:P31 wd:Q56648173 .}
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
  }
```
## Gegevens  uit Wikidata filteren op basis van reference URL's
Dit is op dit moment nodig voor de Gebouwendatabank records, tot we een eigen gebouwendatabankproperty krijgen.
--> Dit is niet ideaal omdat het moet gebeuren via een filter. Dit leidt tot heel zware queries die regelmatig een time-out geven

Onderstaand voorbeeld geeft niet alle record, enkel de records die een subclass zijn van 'openbaar gebouw'.

```
SELECT ?structure ?structureLabel ?refURL
WHERE {
  ?structure p:P31/wdt:P279* ?statement .
  ?statement ps:P31/wdt:P279* wd:Q294422 .
  ?statement prov:wasDerivedFrom ?ref.
  ?ref   pr:P854 ?refURL.
  FILTER (CONTAINS(str(?refURL),'permalink.flandersarchitecture.be')) .
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],en". }
  } 
```