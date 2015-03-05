# Kurzbeschreibung

 Export von Kurs als SCORM-Packet.

# Akteur

 AdministratorIn

# Vorbedingung

* SW-System muss installiert sein
* SW-System sollte via Webbrowser erreichbar sein
* ein Kurs muss vorhanden sein

 TODO: Kurs-Struktur nachtragen

# Nachbedingung

* Kurs ist als SCORM-Packet exportiert

# Trigger

keiner

# Szenarios
1. __Hauptszenario (Standardablauf):__ Kurs als SCORM wird via Webseite hinzugefügt
    1. Kurs auswählen
    2. Kurs in ein SCORM-Packet exportieren
    3. SCORM-Packet in Kursverzeichnis ablegen
2. __Nebenszenario:__ Kurs wird direkt auf dem Zielrechner abgelegt
    1. Ablegen in Kursverzeichnis

# Satzschablone

Beim Exportiern eines Kurses als SCORM-Packet über die AdministratorIn Oberfläche
des SW-Systems muss das "SCORM export"-System den Kurs in ein SCORM-Packet packen
und im Kursverzeichnis ablegen.

Beim Hinzufügen eines Kurses durch den/die AdministratorIn muss das SCORM-Packet
im Kursverzeichnis abgelegt werden.
