# Kurzbeschreibung

 Export von Packet.

# Akteur

 AdministratorIn

# Vorbedingung

* Kurs-Packet muss vorhanden sein

# Nachbedingung

* keine

# Trigger

keiner

# Szenarios
1. __Hauptszenario:__ Kurs-Packet wird via Administrationsoberfläche exportiert.
    1. Kurs-Packet auswählen
    2. Kurs-Packet exportieren
1. __Nebenszenario:__ Kurs-Packet wird als SCORM-Packet via Administrationsoberfläche exportiert.
    1. Kurs-Packet auswählen
    2. SCORM Format wählen
    3. SCORM-Packet exportieren

# Satzschablone

Beim Exportieren der Kurse über die Adminstrationsoberfäche des SW-Systems 
muss das Kurs-Packet im *upload* Verzeichnis vorhanden sein.
Desweiteren  kann zwischen Kurs-Format und SCROM-Format ausgewählt werden.
Das *Export* System muss das Kurs-Packet in ein SCORM-Packet umwandeln,
wenn das SCORM-Format ausgewählt worden ist. Packet wird dann über das
*Packet runterladen* System versendet.
