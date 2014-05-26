# Kurzbeschreibung

 Entfernen von Kursen.

# Akteur

 AdministratorIn

# Vorbedingung

* SW-System muss installiert sein
* SW-System sollte via Webbrowser erreichbar sein

# Nachbedingung

* Kurs ist gelöscht

# Trigger

Kurs wird gelöscht

# Szenarios
1. __Hauptszenario (Standardablauf):__ Kurs wird via Webseite gelöscht
    1. Kurs auswählen
    2. AdministratorIn löscht Kurs
    3. Gleichnamiges Kursverzeichnis wird gelöscht
2. __Nebenszenario:__ Kurs wird direkt auf dem Zielrechner gelöscht
    1. Löschung des Kursverzeichnis

# Satzschablone

Beim Löschen eines Kurses über die AdministratorIn Oberfläche
des SW-Systems muss das "Kurs löschen"-System das gleichnamige Kursverzeichnis
löschen.

Beim Löschen eines Kurses durch den/die AdministratorIn muss das Kursverzeichnis
entfernt werden.
