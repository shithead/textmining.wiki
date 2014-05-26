# Kurzbeschreibung

 Hinzufügen/Aktualisieren von Kursen.

# Akteur

 AdministratorIn

# Vorbedingung

* SW-System muss installiert sein
* SW-System sollte via Webbrowser erreichbar sein
* Kurs muss in gültigen Format sein
* Kurs kann in SCORM-Format sein

# Nachbedingung

* Kurs ist auswählbar

    Kurs =
    {
        Modul = 
        {
            N.A.,
            Kapitel =
            {
                N.A.
            }
        }
    }

# Trigger

Kurs wird hinzugefügt

# Szenarios
1. __Hauptszenario (Standardablauf):__ Kurs wird via Webseite hinzugefügt oder aktualisiert
    1. Kurspacket hochladen
    2. Kurspacket auswählen
    3. Kursdatenstruktur auslesen
    4. Gleichnamiger Kurs wird gelöscht
    5. Erstellung der Verzeichnissstruktur
    6. Entpacken der Kursdaten
2. __Nebenszenario:__ Kurs wird direkt auf dem Zielrechner hinzugefügt oder aktualisiert
    1. Kurspacket in das vorgesehende Verzeichnis hochladen
    2. Kurspacket auswählen
    3. Kursdatenstruktur auslesen
    4. Gleichnamiger Kurs wird gelöscht
    5. Erstellung der Verzeichnissstruktur
    6. Entpacken der Kursdaten

# Satzschablone

Beim Hinzufügen oder Aktualisieren eines Kurses über die AdministratorIn Oberfläche
des SW-Systems muss das "Kurs hinzufügen"-System die Datenstruktur
des Kurspacketes auslesen. Wenn ein gleichnamiger Kurs existiert wird dieser
gelöscht. Anschließend muss das Anlegen der Verzeichnisstruktur vom Kurs erfolgreich
sein und das Entpacken der Kursdatei gelingen.

Beim Hinzufügen oder Aktualisieren eines Kurses durch das direkte Hochladen auf 
den Zielrechner muss das Kurspacket in das hierfür vorgesehende Verzeichnis
abgelegt werden. Weitere Schritte sind identisch mit dem Aktualisieren von Kursen
via Webseite.
