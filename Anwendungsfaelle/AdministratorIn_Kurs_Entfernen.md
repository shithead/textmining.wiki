# Kurzbeschreibung

 Entfernen von Kursen.

# Akteur

 AdministratorIn

# Vorbedingung

* Kurs soll deaktiviert sein

# Nachbedingung

* Kurs ist nicht mehr verfügbar.

# Trigger

keiner

# Szenarios
1. __Hauptszenario:__ Kurs wird via Administratorionsoberfäche entfernt.
    1. Kurs auswählen
    2. Kurs entfernen
    3. Kursverzeichnis im *data* Verzeichnis wird entfernt
2. __Nebenszenario:__ Kurs wird direkt vom AdministratorIn im *data* Verzeichnis
entfernt
    1. Kursverzeichnis entfernen

# Satzschablone

Beim Entfernen eines Kurses über die Administratorionsoberfläche des SW-Systems
sollte vorher der Kurs durch das *Kurs verwalten* System deaktivert werden.
Im Anschluss muss der Kurs durch das *Kurs verwalten* System entfernt werden.

Beim Entfernen eines Kurses durch den/die AdministratorIn muss das Kursverzeichnis
im *data* Verzeichnis entfernt werden.
