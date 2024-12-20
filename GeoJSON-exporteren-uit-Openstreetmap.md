Gebruik de Overpass API
https://overpass-turbo.eu/#

1. Gebruik Openstreetmap, objecten opvragen om het ID van het object te vinden. Bv. 148821203 (Het Groen Geruite huis)
2. Geef volgende QL query in. Noteer het ID. 

```ql
[out:json];
way(148821203);
(._;>;);
out;
```
3. Klik op exporteren. Kies het exportformaat naar keuze, bv. GeoJSON