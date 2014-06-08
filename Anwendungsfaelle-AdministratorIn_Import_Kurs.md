# Kurzbeschreibung

 Import von Kurs-Packet.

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
1. __Hauptszenario:__ Kurs als Packet wird via Administrationsoberflche importiert.
    1. Kurs-Packet auswählen
    2. Kurs-Packet importieren

# Satzschablone

Beim Importieren von Kursen als Packet über die Administrationsoberfläche
des SW-Systems muss das *Kurs import* System das Packet über das 
*Packet hochladen* System auf den Zielrechner übertragen. Anschließend wird
das Packet auf Gültigkeit durch das *Kurs überprüfen* System überprüft und bei
Korrektheit in das *upload* Verzeichnis verschoben.
