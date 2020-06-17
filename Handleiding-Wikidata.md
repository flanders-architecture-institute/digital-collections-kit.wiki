# Voorbeeldqueries
## Handige query service voor beheer collectiedata

Copyright status: Alle objecten in onze collectie,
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



```
function test() {
  console.log("notice the blank line before this function?");
}
```