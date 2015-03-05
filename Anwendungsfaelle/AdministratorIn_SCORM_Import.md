# Kurzbeschreibung

 Import von Kurs-Packet als SCORM-Packet.

# Akteur

 AdministratorIn

# Vorbedingung

* SCORM-Packet muss gültiges Kurs-Packet Format enthalten

 TODO: SCORM-Struktur nachtragen

# Nachbedingung

* keine

# Trigger

keiner

# Szenarios
1. __Hauptszenario:__ Kurs als SCORM Packet wird via Administrationsoberfläche
importiert.
    1. SCORM-Packet auswählen
    2. SCORM-Packet importieren

# Satzschablone

Beim Importieren von Kurs-Packet als SCORM-Packet über die Administrationsoberfläche
des SW-Systems muss das *Kurs-Packet verwalten* System die Funktion *hochladen*
aufrufen um das Packet auf den Zielrechner übertragen. Anschließend entpackt
die *import SCORM* Funktion das SCORM-Packet und überprüft die Metadaten.
Im Anschluß wird das entpackte Kurs-Packet auf Gültigkeit durch
die *überprüfen* Funktion überprüft und bei Korrektheit das packet in das
*upload* Verzeichnis verschoben.
