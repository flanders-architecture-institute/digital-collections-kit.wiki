# Wikidata
* Algemene handleiding: https://www.wikidata.org/wiki/Wikidata:SPARQL_tutorial
* Algemene handleiding Quick Statements: https://www.wikidata.org/wiki/Help:QuickStatements
* Determinatiemethoden voor copyright status: https://www.wikidata.org/wiki/Help:Copyrights/Copyright_determination_method

# Open Refine
## Kolommen concateneren
Formule: `value + cells[‘Column’].value`

## Lege cellen opvullen na een 'split cells with multiple values' actie
Zorg ervoor dat de data worden weergegeven in 'records view'. Maak vervolgens een nieuwe kolom aan, of transformeer de kolom met volgende code:
`row.record.cells[columnName].value[0]`

Hierbij:
* Wordt de parameter columnName tussen "" geschreven.
* `value[0]` betekent heel eenvoudig dat er bij een error een nulwaarde wordt toegevoegd.

Alle info: http://kb.refinepro.com/2012/03/fill-down-right-and-secure-way.html