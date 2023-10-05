# Algemene opzet Notebooks

Jupyter Notebooks zijn een soort van interface waarmee gebruikers de API van het ABS kunnen aanspreken.

Alle programmeertaal bevindt zich in het bestand `abs_op.py`. De code is geschreven in Python en wordt onderhouden door VAi's digitaal strateeg.

De Notebooks zijn opgebouwd in een aantal cellen. Deze bevatten ook Python code die telkens functionaliteiten uit `abs_op.py` oproepen. Iedere cel staat voor een logisch geheel van taken.

Een gebruiker:
* Kan een cel uitvoeren door op 'uitvoeren' te klikken. De volgende cel werkt vervolgens verder op de output van de vorige cel.
* Kan in de cel parameters aanpassen. Deze veronderstellen minimale Python kennis over enkele basis gegevenstypes:
  * [strings](https://www.w3schools.com/python/python_strings.asp)
  * [lists](https://www.w3schools.com/python/python_lists.asp)
  * [dictionaries](https://www.w3schools.com/python/python_dictionaries.asp), zie ook [nested dictionaries](https://www.w3schools.com/python/python_dictionaries_nested.asp)
  * [`True` of `False`](https://www.w3schools.com/python/python_booleans.asp)

De Notebooks werken met twee formaten om data uit te wisselen:
* Excel (XLSX) -- Geen CSV omdat Excel een strakkere specificatie heeft.
* JSON (JSON) (werkt zoals een Python dictionary)
