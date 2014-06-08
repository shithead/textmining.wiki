# Kurzbeschreibung

 Entfernen von Kursen für die Auswahl der NutzerInnnen.

# Akteur

 AdministratorIn, NutzerIn

# Vorbedingung

* Kurs wurde hinzugefügt

# Nachbedingung

* Kurs ist nicht mehr von NutzerInnen auswählbar.

# Trigger

keiner

# Szenarios
1. __Hauptszenario:__ Kurs wird via AdministratorIn Oberfäche
    1. Kurs auswählen
    2. AdministratorIn entfernt Kurs
    3. gleichnamiges Kursverzeichnis im *data* Verzeichnis wird gelöscht
2. __Nebenszenario:__ Kurs wird direkt vom AdministratorIn im *data* Verzeichnis
entfernt
    1. Kursverzeichnis entfernen

# Satzschablone

Beim Entfernen eines Kurses über die AdministratorIn Oberfläche
des SW-Systems muss das *Kurs entfernen* System das gleichnamige Kursverzeichnis
im *data* Verzeichnis entfernen.

Beim Entfernen eines Kurses durch den/die AdministratorIn muss das Kursverzeichnis
im *data* Verzeichnis entfernt werden.
