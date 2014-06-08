# Kurzbeschreibung

 Löschen von Kurs-Packeten aus dem SW-System.

# Akteur

 AdministratorIn

# Vorbedingung

* Kurs wurde hochgeladen

# Nachbedingung

* Kurs ist nicht mehr verfügbar.

# Trigger

keiner

# Szenarios
1. __Hauptszenario:__ Kurs wird via AdministratorIn Oberfäche gelöscht
    1. Kurs-Packet auswählen
    2. Kurs-Packet löschen
2. __Nebenszenario:__ Kurs wird direkt vom AdministratorIn im *upload* Verzeichnis
gelöscht
    1. Kurs-Packet löschen

# Satzschablone

Beim Löschen eines Kurs-Packetes über die AdministratorIn Oberfläche
des SW-Systems muss das *Kurs löschen* System das gleichnamige Kurs-Packet
im *upload* Verzeichnis löschen.

Beim Löschen eines Kurs-Packetes durch den/die AdministratorIn muss das Kurs-Packet
im *upload* Verzeichnis gelöscht werden.
