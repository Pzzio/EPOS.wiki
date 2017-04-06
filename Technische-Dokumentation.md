# Inhaltsverzeichnis

1. Geschaeftsprozesse beschreiben
2. Uebersicht
    * Allgemeiner Planungsablauf
    * Kommunikationsprotokolle
    * Gedanken bei website
        * Wie daten gespeichert werden
    * Gedanken bei server
        * Interner aufbau
        * externer aufbau
    * Datenbank
        * Interner aufbau
        * externer aufbau
        * Wie daten gespeichert werden
3. Infrastruktur
    * Github
    * Entwicklungsumgebungen
    * Debugging Tools
    * Browser
    * ordnerstrukturen (client, server, bilder, js)
4. Aufbau website
    * startseite
    * artikelauswahl
    * artikelansicht
    * warenkorb
    * bestellung abschliessen
    * css
    * javascript
        * auflistung der methoden und deren aufgaben
5. Aufbau server
    * Sessions
    * kommunikation zu db

6. Gesamtsystem Bewertung
7. Petri Netz abgleich
8. Inbetriebnahme

# TODO

# 4. Aufbau der Seite
Die Seite ist als eine Single Page Application (SPA) implementiert, was bedeutet, dass die Seite nicht aus statischen HTML Seiten aufgebaut ist, sondern dynamisch generiert wird.
Technisch gesehen befindet sich ein Nutzer während der Navigation durch die Anwendung stets auf der selben Seite, hat aber den Eindruck selbe stetig zu wechseln. Die Nachfolgenden "Seiten" werden als Screens bezeichnet und sind als die Oberfläche zu verstehen, die der Benutzer zu sehen bekommt und mit welcher er interagiert.

## Startseite (Index Screen)
Dies ist der normale Startpunkt der Applikation, auf die der Benutzer zugreift, sobald er die Anwendung aufruft.