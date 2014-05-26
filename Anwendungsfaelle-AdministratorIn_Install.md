# Kurzbeschreibung

 Installation des SW-Systems.

# Akteur

 AdministratorIn

# Vorbedingung

* muss Zugriff auf den Zielrechner besitzen
* muss Webserver auf den Zielrechner installiert sein

# Nachbedingung

* SW-System ist nutzbar
    * Administration muss sich einloggen können

# Trigger

keiner

# Szenarios
1. __Hauptszenario (Standardablauf):__ SW-System wird installiert und ist nutzbar
    1. entpacken des Datenpacketes (tgz/zip)
    2. Verzeichnisse und Daten werden aus den Zielrechner übertargen
    3. SW-System muss über Webseite ansprechbar sein
    4. Administration loggt sich ein

# Satzschablone

Für die Installation des Sofwaresystems muss das Datenpacket entpackt werden und
die Verzeichnisse und Dateien in das dafür vorgesehende Verzeichniss auf den
Zielrechner übertragen werden.
Für die Nutzbarkeit des SW-Systems sollte dieses nun über den Webbrowser erreichnbar
sein und die Administration einloggen können.
