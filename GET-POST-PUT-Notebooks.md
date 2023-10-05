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

Daarnaast zijn er nog kleinere Python libraries waar `abs_op.py` gebruik van maakt:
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
GET Notebooks halen gegevens op uit het ABS via de API. Opgelet: Rechtstreeks exporteren in Excel vanuit de GUI is sneller. Gebruik enkel GET Notebooks wanneer je dit echt nodig hebt, bv.
* Wanneer je in de GUI niet over selectiemethodes beschikt die verfijnd genoeg zijn.
