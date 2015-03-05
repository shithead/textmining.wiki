## Voraussetzungen

Eingangsdatum: __XML__

Ausgansdatum: __HTML__

Transformer: __XSLT__

Die Eingangsdatum _XML_ wird über _XSLT_ in _HMTL_ umgewandelt.

### Dateiformate

*   xml
*   dtd
*   xslt
*   html
*   js
*   css
*   pl

#### Modelle
##### xml und dtd

Die xml-Dateiestruktur wird durch eine System dtd-Datei schematisiert.
Dies geschieht durch das Einbinden der dtd-Datei in die xml-Datei.

![Die graphische Darstellung der dtd-Datei.](../dtd_graph.svg "DTD in Graphviz")
![](./dtd_graph.svg "DTD in Graphviz")


##### xslt, html

Die xslt-Datei gibt das Regelwerk (Grammatik) wieder, wie der xml-Dateiinhalt
in die html-Datei umzuwandeln ist.
Die zu benötigen Templatefunktionen für das _XSLT_ wurden aus dem
dargestelltem Schema in der dtd-Datei entnommen.

Für das Design des angezeigtem  _HTML_ wird das Frontend-Framework 
[_Bootstrap_][bootstrap] verwendet.
Desweiteren werden Funktionen in das _HTML_ genutzt, welche in Javascript (js)
geschrieben sind. Die hierfür verwendeten Bibliotheken sind jQuery und die
zum Framwork _Bootstrap_ gehörigenden Dateien.

[bootstrap]: http://getbootstrap.com

#### Controller

##### pl

Perlscripte. Die Scriptsprache Perl wird im Controllerlayer
verwendet. 
Die Auslieferung der html-Dateien und die interaktion mit dem/der NuterzIn
erfolgt über:

*   Framework [_mojolicious_][mojo] 
*   _CGI_-Scripte

[mojo]: http://mojolicio.us/

Enthält:

* Processor für die Umwandlung der xml-Dateien mit dem xslt-Schema in _HTML_.
* erstellt und löscht Verzeichnisse und Dateien
* ausliefern der html-Dateien
* bereitstellen Zugriffsschutz

##### Verzeichnisstruktur

    .
    ├── cgi-bin
    ├── data
    ├── lib
    ├── public
    │   └── layouts
    │       ├── css
    │       ├── img
    │       └── js
    └── res


cgi-bin enthält benötigte _CGI_-Scripte in _Perl_ geschrieben.

    cgi-bin
    └── index.cgi
        └── ...

data enthält die Kurse.

    data
    ├── kursname
    │   ├── modul.xml
    │   └── ...
    └── ...

lib enthält abhängigen Bibliotheken für die Perlscripte.

    lib
    └── bibliothek.pm
        └── ...

public enthält die umgewandelten html-Dateien. Zusätzlich sind dort
alle verfügbaren Stylsheets und Javascript Dateien zu finden.

    pubilc
    ├── kursname
    │   ├── modulname
    │   │   ├── kapitel_nr
    │   │   │   ├── page_nr.html
    │   │   │   └── ...
    │   │   └── ...
    │   └── ...
    └── ...

Kursverzeichnisstruktur wird durch die Perlscripte erstellt.

res enthält Ressourcendateien für die Perlscripte.

    res
    ├── MANIFEST
    ├── course.dtd
    ├── course.xsl
    └── ...

