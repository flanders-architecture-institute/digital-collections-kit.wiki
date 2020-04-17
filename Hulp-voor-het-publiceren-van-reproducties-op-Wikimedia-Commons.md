# Vooraf
* Zorg dat het object gepubliceerd is op collectie.vai.be
* Zorg dat het object [[beschreven is op Wikidata|Hulp voor het publiceren van collectiestukken op Wikidata]]. Wij laden nooit beelden op zonder dat de data eerst op Wikidata staan.

# Workflow
## Maak de beelden klaar
* Zorg dat de afbeeldingen in jpeg zijn, met het kleurprofiel srgb. Zie [[deze pagina|Bestanden bewerken voor online publicatie (met XnView)]] over hoe je dat doet.
* Embed (bij voorkeur) volgende metadata in de afbeeldingen door gebruik te maken van Exiftool. Zie [[deze pagina|Working with Exiftool]] over hoe je dat doet.

**Metadata**


## Maak de metadata klaar
* Gebruik onze exporttool om de nodige metadata uit het ABS te trekken. Vaak kan dit door in je query een combinatie te maken van het archief waartoe het object behoort + het veld dat aangeeft of iets is gedigitaliseerd of niet. (of - nog preciezer - de datum van digitalisering)
* Doe extra controles op het publiek domeinkarakter van je afbeelding op basis van de vervaardiger en op basis van de datum van creatie. De vervaardiger moet 70 jaar overleden zijn of het object moet dateren van voor 1914. Voldoet het object niet aan deze vereisten, dan kan het object niet op Wikidata worden gepubliceerd. Verwijder de afbeelding uit je werkfolder.
* Gebruik de queryservice van Wikidata om de Q-nummers van de objecten te vinden.

Dit kun je met volgende modelquery:
`SELECT ?object ?object_number
WHERE { 
  ?object wdt:P361 wd:Q77201056 .
  ?object wdt:P217 ?object_number
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],nl,en". } # If there is Dutch text, give me the Dutch text. If there is no Dutch text, give me the English text
}`

