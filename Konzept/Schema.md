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

[[/Konzept/images/dtd_graphviz.png]]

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

[mojo]: http://mojolicio.us/

Enthält:

* Processor für die Umwandlung der xml-Dateien mit dem xslt-Schema nach _HTML_.
* erstellt und löscht Verzeichnisse und Dateien
* ausliefern der html-Dateien
* bereitstellen Zugriffsschutz

##### Verzeichnisstruktur

    .
    ├── data
    ├── lib
    ├── script
    ├── t
    └── textmining.conf


_data_ enthält die Kurse.

    data
    ├── <kursname>
    │   ├── corpus
    │   │   └── <corpus>.vrt
    │   ├── library
    │   │   └── <biblographie>.xml
    │   ├── module
    │   │   └── <module>.xml
    │   └── res
    │       ├── image
    │       │   └── ...
    │       └── ...
    └── ...

Kurse enthalten Verzeichnisse für Corpus, Biblographie (library), Modul und weitere Ressourcen (res).

_res_ enthält zusätzliche Ressourcendateien für die Module, wie zum Beispiel Bilder.

    res
    ├── image
    │   └── ...
    └── ...

_lib_ enthält abhängigen Bibliotheken für die Perlscripte.

    lib
    ├── <perl-module>.pm
    └── Textmining
        ├── Assert
        │   └── ...
        ├── Course
        │   └── ...
        ├── Plugin
        │   └── ...
        ├── public
        │   └── ...
        ├── templates
        │   └── ...
        └── ...

_public_ enthält die umgewandelten html-Dateien. Zusätzlich sind dort
alle verfügbaren Stylsheets und Javascript Dateien zu finden.

    pubilc
    ├── course
    │   ├── <kursname>
    │   │   ├── <modulname>
    │   │   │   ├── <nr>_<kapitel>
    │   │   │   │   ├── <nr>_<page>.html
    │   │   │   │   └── ...
    │   │   │   └── ...
    │   │   └── ...
    │   └── ...
    └── ...

Kursverzeichnisstruktur wird durch den Controller erstellt.

_templates_ enthält Schemadateien für Mojolicious und die Regeldatein für das XSLT.

    templates
    ├── <controllername>
    │   ├── <view>.html.ep
    │   └── ...
    ├── layouts
    │   ├── default.html.ep
    │   └── ...
    └── res
        └── xsl
            └── ...

_script_ enthält das Startscript.

    script
    └── textmining

_t_ enthält die Testscripte

    t
    ├── <nr>_<name>.t
    └── ...

_textmining.conf_ enthält die Konfiguration.
