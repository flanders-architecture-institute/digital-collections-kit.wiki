# Algemene opzet Notebooks

Jupyter Notebooks zijn een soort van interface waarmee gebruikers de API van het ABS kunnen aanspreken.

Alle programmeertaal bevindt zich in het bestand `abs_op.py`. De code is geschreven in Python en wordt onderhouden door VAi's digitaal strateeg. De notebooks staan samen met `abs_op.py` in een privaat [Github repo](https://github.com/flanders-architecture-institute/vai_abs)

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
* JSON (werkt zoals een Python dictionary)

# Software
Het meest eenvoudige is om een speciale Python distributie te installeren: [Anaconda](https://www.anaconda.com/). Anaconda is een data science platform die komt met enkele interessante Python modules die daarna niet meer apart hoeven te worden geÏnstalleerd.

De drie belangrijkste componenten zijn:
* [Python 3](https://www.python.org/)
* [Jupyter Notebooks](https://jupyter.org/)
* [Pandas](https://pandas.pydata.org/): Een Python libary voor dataverwerking

Daarnaast zijn er nog kleinere Python libraries waar `abs_op.py` gebruik van maakt en die Anaconda meelevert:
```python
import requests
import json
import pandas as pd
from getpass import getpass
import time
from datetime import datetime
import re
import os
import subprocess
```
# Voor het eerste gebruik
* Zorg dat Anaconda correct geïnstalleerd is
* Download het [Github repo](https://github.com/flanders-architecture-institute/vai_abs) (Privaat)
* Maak op je C-schijf een standaard folder aan voor output van de Notebooks: `C:\code_output`
* Regel ABS authenticatie met de digitaal strateeg

# GET Notebooks
`GET` Notebooks halen gegevens op uit het ABS via de API. Opgelet: Rechtstreeks exporteren in Excel vanuit de GUI is sneller. Gebruik enkel GET Notebooks wanneer je dit echt nodig hebt, bv.
* Wanneer je in de GUI niet over selectiemethodes beschikt die verfijnd genoeg zijn.
* Wanneer de Excel output van de GUI niet voldoende is.

Standaard presenteren de Notebooks de informatie in XLSX. De gebruiker heeft ook de keuze om een export in JSON te maken.

# POST Notebooks
`POST` Notebooks maken nieuwe ABS records aan via de API. Dit gebeurt door metadata in JSON-formaat aan de API aan te bieden. Er zijn Notebooks die een door een gebruiker aangeleverde Excel omzetten naar JSON en deze vervolgens naar de API zenden. Andere Notebooks verwachten van de gebruiker een kant-en-klare XLSX.

Bij een `POST`-opdracht wordt een nieuw record aangemaakt. Er wordt dus een nieuw `id` aangemaakt.

Enkele eigenschappen
* De Notebooks leveren meestal een JSON-rapport op met de nieuwe aangemaakt ids
* Je hebben een `approval = True` of `approval = False` optie. Bij `False` komen de nieuw gemaakte records eerst in je controletab terecht. Bij `True` worden ze meteen goedgekeurd. (Bij meer dan 200 records is het doorgaans aangeraden meteen goed te keuren. Test in dat geval eerst enkele uploads uit.)

# PUT Notebooks
`PUT` Notebooks passen **BESTAANDE** ABS records aan via de API. Ze zijn daarmee ook het gevaarlijkst! Testen en controleren is de boodschap. Bij twijfel, contacteer de digitaal strateeg.

De werking en eigenschappen komen overeen met de `POST` Notebooks, met dat verschil dat er altijd een `id` moet worden meegegeven. Het `id` bepaalt welk record wordt aangepast.


