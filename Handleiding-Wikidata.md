# Voorbeelden van gebruik
## Handige query service voor beheer collectiedata
Door collectiedata op te laden in Wikidata kan gebruik worden gemaakt van de Wikidata query service om beheersacties te doen op je collectie.

**Copyright status: Alle objecten in onze collectie,**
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

**Copyright status: Alle objecten in onze collectie,**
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

Alle beelden uit de collectie van het Vlaams Architectuurinstituut,
* Met een bekende vervaardiger
* Met eventueel een datum
* Als de vervaardiger bekend is geef mij geboorte- en overlijdensdatum en het ID van ODIS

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
  OPTIONAL {?archcreator wdt:P1764 ?foihid .}
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],nl,en". } # If there is Dutch text, give me the Dutch text. If there is no Dutch text, give me the English text
}
```