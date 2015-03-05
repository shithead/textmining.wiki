# Kurzbeschreibung

 Hinzufügen/Aktualisieren von Kursen.

# Akteur

 AdministratorIn

# Vorbedingung

* Kurs-Packet muss importiert sein

# Nachbedingung

* Kurs-Packet ist als Kurs hinzugefügt

# Trigger

keiner

# Szenarios
1. __Hauptszenario:__ Kurs wird aus Kurs-Packet via Administrationsoberfläche
hinzugefügt oder aktualisiert
    1. Kurs-Packet auswählen
    2. als Kurs hinzufügen/aktualisieren
2. __Nebenszenario:__ Kurs wird direkt auf dem Zielrechner hinzugefügt oder aktualisiert
    1. Verzeichnis für entpackten Kurs im *data* Verzeichnis erstellen
    2. Kurspacket aus dem *upload* Verzeichnis entpacken

# Satzschablone

Beim Hinzufügen oder Aktualisieren eines Kurses über die Administrationsoberfläche
des SW-Systems muss sich das Kurs-Packet im *upload* Verzeichnis befinden.
Das *Kurs-Packet verwalten*-System erstellt im *data* Verzeichnis ein Verzeichnis
mit dem Namen des Metatag _title_ des Kurses.
Wenn ein gleichnamiges Kursverzeichnis existiert wird dieses entfernt.
Für ein erfolgreiches Ergebnis muss das Anlegen der Verzeichnisstruktur vom
Kurs erfolgreich sein und das Entpacken der Kursdateien gelingen.

Beim Hinzufügen oder Aktualisieren eines Kurses durch den/die AdministratorIn muss
das Kursverzeichnis im *data* Verzeichnis per Hand angelegt werden.
