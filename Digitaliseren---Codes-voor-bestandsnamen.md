## OPTIONEEL: Tag 'con'
De tag `con` voeg je aan de bestandsnaam toe wanneer je naast de verwijzing naar het archiefbestanddeel ook wilt aangeven uit welke container het origineel komt. Dit doe je bij erg grote archiefbestanddelen, waarbij er enkel een nadere ontsluiting is op containerniveau, bv. een diacollectie, waarbij iedere diahouder een container is.

Regels:
* Komt meteen achter het archiefnummer
* De waarde kan variëren, afhankelijk van de stijl van containernummers. Zorg voor voorloopnullen zodat containers in volgorde worden gesorteerd.
* Wordt niet gebruikt voor objecten

Voorbeeld:

## VERPLICHT: Tag 'img'
De tag `img` voeg je altijd toe aan de bestandsnaam. De tag wordt gebruikt om verschillende reproducties van hetzelfde item aan te geven. (Bv. drie reproducties van dezelfde maquette uit een andere hoek)

Regels:
* Komt meteen achter het archiefnummer, tenzij...
* ... er een `con`-tag aanwezig is. in dat geval komt de `img`-tag meteen achter de `con`-tag.

Voorbeeld:

## CONDITIONEEL: Paginatag (r/v)
De tag `r` of `v` wordt toegepast bij 2D-materiaal waarbij zowel de voor- als achterkant wordt gedigitaliseerd. (Bv. een foto met een opschrift op de achterkant):
* `r` staat voor 'recto', de voorkant van het document 
* `v` staat voor 'verso', de achterkant van het document

Regels:
* Komt altijd meteen na de `img`-tag

## CONDITIONEEL: Tag 'shot'
De tag `shot` wordt enkel toegepast bij Masterbestanden (zie onder bij Eindtags). Via deze tag wordt een onderscheid gemaakt tussen verschillende opnames die later aaneen worden gestitched tot één reproductie.

**!!!Merk op het verschil met de `img`-tag!!!** Een `img`-tag maakt een onderscheid tussen verschillende reproducties. Een `shot`-tag maakt een onderscheid tussen verschillende opnamen die later samen worden gevoegd tot één reproductie. Daarom kan de `shot`-tag enkel gebruikt worden voor Masters.

Regels:
* Komt altijd meteen voor de eindtag
* Kan enkel worden gebruikt bij Masterbestanden (met eindtag `M`)  

## VERPLICHT: Eindtags (M/B/W)
Voor de bestandsnamen van digitale reproducties maakt het VAi gebruik van drie codes:
* `M`: Staat voor Master. Een bestand met M betekent dat het gaat om de beelden zoals ze uit de scanner of het fototoestel komen, zonder bewerking
* `B`: Staat voor Bewerkt. Een bestand met B betekent dat het beeld is bewerkt (bv. rechtgezet, gecropt etc.)
* `W`: Staat voor Werkfoto. Een bestand met W betekent dat het beeld is gemaakt als werkfoto. Het is niet gemaakt binnen een gecontroleerde flow en heeft geen Master of Bewerking.