# Testing Konzeption
Für das Testing der Applikation wurde auf zwei verschiedene Weisen vorgegangen: zum einen wurden Unit-Tests für den Python-Server im Backend und das JavaScript im Frontend geschrieben und ausgeführt, zum anderen wurden auch zahlreiche Testfälle händisch von Teammitgliedern überprüft.
Insgesamt ergibt sich eine Anzahl von 450 Test-Cases, die von beiden Verfahren abgeprüft wurden.

## Vorgehen Unit-Test im Backend

### Cookies / Sessions
1. Ziel: Zeigen das nach 30s die Cookies ohne Refresh ablaufen
2. Ziel: Zeigen dass nach einem refresh die  Cookie Lebensdauer verlängert wurde
3. Ziel: zeigen dass nach einem refresh die  Cookie Lebensdauer 600s beträgt
4. Ziel: zeigen dass die Sessions auch dan noch mit ihren Cookies durchkommt wenn andere abgelehnt worden sind.
5. Ziel: Testen das dass vermischen von refreshten und nicht refreshten Cookies kein Problem darstellt.


## Vorgehen Unit-Test im Frontend
## Vorgehen Nutzer-Test im Frontend