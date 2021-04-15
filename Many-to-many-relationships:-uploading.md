Deze pagina bevat verschillende syntaxen voor verschillende use cases om info op te laden die wordt opgeslagen in een many-to-many relationship.

# Relationship archive_object_xrefs
Deze relatie linkt objecten met het archiefbestanddeel waartoe ze behoren.

## Identificatie relatie
* id: `78` (Dit id vind je door te browsen in de 'types'-json van het ABS. Kijk per entiteit in de sectie 'types')
* naam in archief- of objectrecord: `archive_object`

## Nieuwe relaties leggen
### Patroon JSON

```json
{
	"node_id": 1,
        "id": "764",
        "record": {
		"object_number": "obj-0004179",
		"title": "Fotodoos betreffende de werken tot het bouwen van de autosnelweg \"Koning Boudewijn\" te Wommelgem",
		"thesaurus_object_type_id": 21,
		"archive_id": 5520,
		"id": "764"
	"relationships": {
		"78": [{
			"target_id": "5637"
		}]
	},
}
```


### JSON creatie code (Python)
Onderstaande snippet kan worden gebruikt om de JSON te vormen op basis van een Excel met daarin de objecten opgelijst.

```python
import json
import pandas as pd

print("We gaan uit van volgende locatie: C:\\ABS-API_workspace\\")
excelloc = input("Geef de naam van het excelbestand: ")
excelloc = "C:\\ABS-API_workspace\\" + str(excelloc)
targetid = input("Geef het database-id van het archiefbestanddeel waaraan moet worden gelinkt: ")

putdf = pd.read_excel(excelloc, na_filter=False, dtype=object) # Dit is heel belangrijk. Lege waarden moeten leeg blijven.
tempputlist = putdf.to_dict('records')
defputlist = []

for rec in tempputlist:
    putrec = {}
    putrec['node_id'] = node_id
    temprec = {'target_id': target_id} 
    putrec['relationships'] = {}
    putrec['relationships']['78'] = [] # Aan te passen naargelang de relatie
    putrec['relationships']['78'].append(temprec)
    putrec['id'] = rec['id']
    putrec['record'] = rec
    defputlist.append(putrec)

print("Controleer de defputlist. We hebben een JSON-bestand gecreëerd.")
controlcontent = json.dumps(defputlist)
timestr = time.strftime("%Y%m%d-%Hh%Mm%Ss")
controlfile = open("C:\\ABS-API_workspace\\" + str(timestr) + "_defputlist.json", "x")
controlfile.write(controlcontent)
controlfile.close()
```
