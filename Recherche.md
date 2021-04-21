# Modellierung

## Bestehende Ansätze

* Multi-Contextual and Multi-Aspect Analysis for Road Surface Type Classification Through Inertial Sensors and Deep Learning: [https://github.com/Intelligent-Vehicle-Perception/Road-Surface-Type-Classification-2](https://github.com/Intelligent-Vehicle-Perception/Road-Surface-Type-Classification-2) [https://github.com/Intelligent-Vehicle-Perception/Road-Roughness-Condition](https://github.com/Intelligent-Vehicle-Perception/Road-Roughness-Condition)
[Konferenzpräsentation](https://www.researchgate.net/publication/346276068_Multi-Contextual_and_Multi-Aspect_Analysis_for_Road_Surface_Type_Classification_Through_Inertial_Sensors_and_Deep_Learning_Presentation)
* [Road Surface Classification with Images Captured From Low-cost Cameras — Road Traversing Knowledge (RTK) Dataset](https://towardsdatascience.com/road-surface-classification-150f9874faef)
  * Unterschiedliche Modelle für die Surface Quality basierend auf unterschiedlichen Straßenbelägen (asphalt, paved, unpaved)
  * Definition einer "Region of Interest" (ROI) --> z.B. nur Straßenausschnitt als relevanter Teil eines Bildes
  * Kompletter Code und Daten verfügbar
  * https://github.com/thiagortk/Road-Surface-Classification
    * Implementierung in Tensorflow
* [Road surface detection and differentiation considering surface damages](https://towardsdatascience.com/road-surface-semantic-segmentation-4d65b045245)
  * [https://link.springer.com/article/10.1007/s10514-020-09964-3](https://link.springer.com/article/10.1007/s10514-020-09964-3)
  * Implementierung mit Fastai: https://github.com/thiagortk/Road-surface-detection-and-differentiation-considering-surface-damages
* https://developers.arcgis.com/python/sample-notebooks/automate-road-surface-investigation-using-deep-learning/
  * Notebook zum Thema "Crack detection", also Risse im Asphalt erkennen
* Paper: [Assessment of Deep Convolutional Neural Networks for Road Surface Classification](https://ieeexplore.ieee.org/abstract/document/8569396/)
  * Klassifizieren _asphalt, dirt, grass, wet asphalt, cobblestone, snow_ mittels ResNet50 und InceptionV3
  * ganzes Bild klassifizieren führt zu Overfitting, nur ROI betrachten ist besser für die Performance
  * Datensatz zusammengefügt aus 6 bestehenden Datensätzen und Google Bildsuche; 1000 Bilder pro Klasse
  * Genauigkeit: >88%

# Daten laden

## Open Street Map 

* Overpass API: für Datennutzung (read-only), bis zu 10 Mio. Elemente pro Minute, Datenselektion nach Ort, Object type, *tag properties*, proxomity, ...
* Sollten wir Probleme haben, die Queries richtig zu definieren, kann vielleicht das [Overpass Turbo Tool](https://wiki.openstreetmap.org/wiki/Overpass_turbo#Running_queries) hilfreich sein -- ein Web Tool, das mit dem man Overpass Queries ausführen kann
* Es gibt verschiedene Wege, um die Overpass API aufzurufen:
  * OSMPythonTools: https://wiki.openstreetmap.org/wiki/OSMPythonTools
  * requests oder overpy oder auch einfach aus der Command line: https://towardsdatascience.com/loading-data-from-openstreetmap-with-python-and-the-overpass-api-513882a27fd0
  * curl: https://towardsdatascience.com/loading-data-from-openstreetmap-with-python-and-the-overpass-api-513882a27fd0
  * osmnx: https://automating-gis-processes.github.io/2017/lessons/L7/retrieve-osm-data.html (vielleicht nicht flexibel genug, so der erste Eindruck)

## Mapillary

* https://blog.mapillary.com/update/2020/02/06/mapillary-data-in-jupyter.html

# Daten verarbeiten in Python

## Open Street Map

* Pyrosm package: https://pyrosm.readthedocs.io/en/latest/
* Für kleinere Ausschnitte (2km) besser osmnx, weil man hier besser angeben kann, welchen Punkt man möchte: https://github.com/gboeing/osmnx

# Geodaten
* [Geofabrik](https://download.geofabrik.de/europe/germany/baden-wuerttemberg.html)
* [Map dataset](https://www.naturalearthdata.com/)


## Mapillary

* [Mapillary Object Detection](https://help.mapillary.com/hc/en-us/articles/115000967191-Object-detections)
* [Mapillary API](https://www.mapillary.com/developer/api-documentation/#images)
* [Mapillary Research Dataset](https://www.mapillary.com/dataset/vistas?pKey=aFWuj_m4nGoq3-tDz5KAqQ&lat=23.772647702173813&lng=7.141788916646419&z=1.677238704374886) 
* [How to Use Mapillary Data in Jupyter Notebooks ](https://blog.mapillary.com/update/2020/02/06/mapillary-data-in-jupyter.html)

## Open Street Map

* [OpenStreetMap Surface Tag](https://wiki.openstreetmap.org/wiki/Key:surface)
* [OpenStreetMap Smoothness Tag](https://wiki.openstreetmap.org/wiki/DE:Key:smoothness)
* [OpenStreetMap Smoothness Klassifizierungs Hilfestellung](https://wiki.openstreetmap.org/wiki/Berlin/Verkehrswende/smoothness)
* [OpenStreetMap Features -Wiki](https://wiki.openstreetmap.org/wiki/DE:Map_Features)


# Cloud Computing / Storage

## Google Colab

* https://colab.research.google.com/notebooks/intro.ipynb
* Notebooks aus GitLab clonen, die könnnen dann max. 12h auf "Google Cloud" rechnen
* für tensorflow ist GPU & TPU Kapa verfügbar (wie viel ist unklar und schwankt nach Tageszeit)
* mir kam es beim austesten jetzt SEHR langsam vor
* Problem: wie kriegt man Daten rein & raus
  * eigentlich nur über Google Drive und gerade "Zugriff auf sehr viele Dateien in kurzer Zeit" sind wohl ein Problem (man kann die Daten aber vom Drive in die VM kopieren - aber das dauert natürlich auch)
  * Zum Speichern des Modells im Drive kann man diese Anleitung benutzen: https://medium.com/@ml_kid/how-to-save-our-model-to-google-drive-and-reuse-it-2c1028058cb2
  


## Azure

* Azure ML: Azure ML studio für ML experimenting (+ experiment tracking)
* Kosten für Compute Ressourcen in Azure ML: gestaffelt nach CPU/GPU, je nach Kernen, RAM etc. Günstige GPU ca. 3$/h
* Azure Storage für Datenspeicherung gibt es auch, das sollte deutlich günstiger sein


# Interessante Python-Pakete
* https://pyrosm.readthedocs.io/
* https://geopandas.org/index.html