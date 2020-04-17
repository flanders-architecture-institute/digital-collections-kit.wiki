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
* Gebruik de queryservice van Wikidata om de Q-nummers van de objecten te vinden.

Dit kun je met volgende modelquery (Dit geeft alle objecten van het Engetrimarchief):
```
SELECT ?object ?object_number
WHERE { 
  ?object wdt:P361 wd:Q77201056 .
  ?object wdt:P217 ?object_number
  SERVICE wikibase:label { bd:serviceParam wikibase:language "[AUTO_LANGUAGE],nl,en". }
}
```
Exporteer vervolgens je resultaten in een CSV.

## Creëer een uploadlijst in Pattypan
* Open pattypan.jar
* Geef de folder in met je klaargemaakte bestanden
* Selecteer volgende metadata
    * Veld 1
    * Veld 2

## Voeg alle data samen in de Pattypan upload lijst
### path
Laat dit ongemoeid

### Name en title
Dit is hetzelfde. De meest eenvoudige manier is om gewoon te noteren `Item from the [] archive/collection, ref. <object_number>`. Je kunt dit eenvoudig doen door te knippen en te plakken in Excel.

### Description
Dit is onze eigenlijke formele titel. (Veld "title") uit de ABS-export. Neem deze gewoon over. Zorg dat zowel je Pattypan-lijst als ABS-export gesorteerd is op objectnummer.
