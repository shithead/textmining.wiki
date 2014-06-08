# Kurzbeschreibung

 Import von Kurs als SCORM-Packet.

# Akteur

 AdministratorIn

# Vorbedingung

* SCORM-Packet muss gültiges Kurs Format enthalten

 TODO: SCORM-Struktur nachtragen

# Nachbedingung

* keine

# Trigger

keiner

# Szenarios
1. __Hauptszenario:__ Kurs als SCORM Packet wird via Administrationsoberflche
importiert.
    1. SCORM-Packet auswählen
    2. SCORM-Packet importieren

# Satzschablone

Beim Importieren von Kursen als SCORM-Packet über die Administrationsoberfläche
des SW-Systems muss das *SCORM import* System das SCORM-Packet über das 
*Packet hochladen* System auf den Zielrechner übertragen. Anschließend entpackt
das *SCORM import* System das SCORM-Packet. Im Anschluß wird das entpackte
Kurs-Packet auf Gültigkeit durch das *Kurs überprüfen* System überprüft und bei
Korrektheit in das *upload* Verzeichnis verschoben.
