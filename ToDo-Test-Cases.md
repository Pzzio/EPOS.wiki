## Seitenbuilding
* Direkter Zugriff auf Artikelseiten
* Direkter Zugriff auf Checkout
* Cart-Erzeugung
## Checkout (Server Validation)
* Checkout mit einer falschen Payload:
  * Anzahl (null, negativ)
  * Preise (null, weniger, mehr, negativ)
  * Zusatzzutaten
## Session Handling
* Wie wird mit genau 50 offenen Sessions umgegangen
* Wie wird mit mehr als 50 offenen Sessions umgegangen
## Security
* Direkter Zugriff auf die Datenspeicher (JSON Files)
* Händischer HTTP Request (direkter Get/Post in der URI Leiste)
## Darstellung in den verschiedenen unterstützten Browsern
* Chrome
* Safari 
* Firefox
## Black Box Tests
### Funktionstests (Kunde)
* Richtiges Laden der Website überall
* Anzeigen aller Artikel
* Anzeigen der Informationen zu einzelnen Artikeln
* Hinzufügen des Artikels zum Warenkorb
* Mehrfaches Hinzufügen des gleichen Artikels 
* Anzeigen und Auswählen der Zusatzzutaten, Passen mögliche Zusatzzutaten zu Pizza
* nachträgliches Entfernen der Zusatzzutat
* Hinzufügen des geänderten Artikels (Korrektheit)
* Einsehen des Warenkorbs, Änderung des Warenkorbs(Artikel entfernen oder ändern)
* Änderungen vornehmen oder verwerfen
* vollständiges Leeren des Warenkorbs
* Bestellen und Bezahlen der Artikel
* **Ausgeben eines Fehlers bei Bestellung außerhalb der Öffnungszeiten** 
* Bestätigung und Verarbeitung des Lieferformulars 
------------------------
(**sind nicht möglich**)
* Möglichkeit Bestellung abbrechen
* Bezahlungsvorgang: alle möglichen Zahlungsoptionen können ausgewählt werden
* nur eine Zahlungsoption darf gewählt werden
* Bestätigung der Zahlungsoption
* korrekte Abwicklung der Zahlungsoption, nach Bezahlung Bestätigung senden
* Abbrechen eines Zahlungsvorgangs
-----------------------
### Stresstests
* Tägliche Erstellung von Komplett Backup 1h nach Schließung
* Authentifikationsinformationen(z.B.zu Paypal): Speicherung in symmetrisch verschlüsselten Datei auf Dateisystem
* System muss max. 20h verfügbar sein
* Verarbeitung 50 gleichzeitiger Aufrufe
* Hinweis auf Belastung bei mehr als 50 parallelen Aufrufen
* Richtiges Verhalten bei Abbruch der Eingabe der LIeferadresse
* Testen des Lieferformulars auf richtige Eingabe
* (50 gleichzeitige Abbrüche bei Bezahlungsvorgang,..)
### JS Unit Test
* Initialisierung der Seite
* fehlerfreier Aufruf aller Seiten
* Einfügen einer Pizza in den Warenkorb
* Einfügen aller Pizzen in den Warenkorb
* Einfügen von 1000 zufälligen Pizzen in den Warenkorb
* Leeren des Warenkorbes