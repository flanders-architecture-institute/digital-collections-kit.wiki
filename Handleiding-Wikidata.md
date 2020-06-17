# Voorbeeldqueries
## Handige query service voor beheer collectiedata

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

