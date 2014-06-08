# Kurzbeschreibung

 Hochladen von Kurs-Packet.

# Akteur

 AdministratorIn

# Vorbedingung

* Kurs-Packet muss gültiges Format enthalten

 TODO: Kurs-Struktur nachtragen

# Nachbedingung

* Kurs-Packet ist verfügbar

# Trigger

keiner

# Szenarios
1. __Hauptszenario:__ Kurs-Packet wird via Administrationsoberfläche hochgeladen.
    1. Kurs-Packet auswählen
    2. Kurs-Packet hochladen

# Satzschablone

Beim Importieren von Kursen als Packet über die Administrationsoberfläche
des SW-Systems muss das *Kurs-Packet verwalten* System das Packet über die
*hochladen* Funktion auf den Zielrechner übertragen. Anschließend wird
das Packet auf Gültigkeit durch die *überprüfen* Funktion in dem
*Kurs-Packet verwalten* System überprüft und bei Korrektheit in das
*upload* Verzeichnis verschoben.
