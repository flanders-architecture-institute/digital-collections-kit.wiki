Beelden kunnen in het ABS worden opgeladen in de [image module](https://vai.qi-cms.com/content/edit/node_id/1/type_id/197/).

Dit loopt in vier stappen:
1. Controleren of de beelden VOLLEDIG zijn en dat de BESTANDSNAMEN correct zijn toegekend (Nog geen logica toegevoegd in Jupyter Notebook)
1. De beelden resizen en transcoderen naar sRGB JPEG via Jupyter Notebook 'VAi_ABS_images'
1. JSON-metadata genereren bij de beelden via Jupyter Notebook 'VAi_ABS_images'
1. Beelden en metadata uploaden via FTP

# Volledigheid en bestandsnamen

Het Jupyter Noteboek 'VAi_ABS_images' maakt automatisch verplichte metadata aan met behulp van elementen in de bestandsnaam. De bestandsnaam dient correct te zijn opgesteld volgens de **interne VAi regels** voor bestandsnamen.

# Beelden resizen en transcoderen

