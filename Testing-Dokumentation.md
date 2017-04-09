# Testing Konzeption
Für das Testing der Applikation wurde auf zwei verschiedene Weisen vorgegangen: zum einen wurden Unit-Tests für den Python-Server im Backend und das JavaScript im Frontend geschrieben und ausgeführt, zum anderen wurden auch zahlreiche Testfälle händisch von Teammitgliedern überprüft.
Insgesamt ergibt sich eine Anzahl von 471 Test-Cases, die von beiden Verfahren abgeprüft wurden.

## Vorgehen Unit-Test im Backend
<img src="https://github.com/Pzzio/EPOS/blob/master/unitTestsImg/JS_unit_test.png">
<img src="https://github.com/Pzzio/EPOS/blob/master/unitTestsImg/JS_unit_test_failure_1.png">
<img src="https://github.com/Pzzio/EPOS/blob/master/unitTestsImg/JS_unit_test_failure_2.png">
<img src="https://github.com/Pzzio/EPOS/blob/master/unitTestsImg/JS_unit_test_failure_3.png">
<img src="https://github.com/Pzzio/EPOS/blob/master/unitTestsImg/JS_unit_test_failure_4.png">

### Cookies / Sessions
1. Ziel: Zeigen das nach 30s die Cookies ohne Refresh ablaufen

    Ablauf: es wurden einfach 50 Sessions eröffnet welche 200 erwarten. darauf hin wurden 50 weitere beantragt um entsprechend zu testen dass der Server jetzt Keine mehr Aktzeptiert (return 503). nach einer 40s Pause wurden dan wieder 50 beantragt. diese sollten mit 200 durchkommen.

    Test mit Funktion: Cookie_Freigabe_30s_noRefresh

    Ergebnis: BESTANDEN

2. Ziel: Zeigen dass nach einem refresh die  Cookie Lebensdauer verlängert wurde

    Ablauf: es wurden einfach 50 Sessions eröffnet welche 200 erwarten. Diese 50 Sessions (selber Cookie) machen sofort eine neue anfrage (also einen refresh) ebenfals 200 erwartet. darauf hin wurden 50 weitere beantragt um entsprechend zu testen dass der Server jetzt Keine mehr Aktzeptiert (return 503). nach einer 40s Pause werden dan wieder 50 beantragt. diese sollten mit 503 zurückkommen.

    Test mit Funktion: Cookie_Freigabe_30s_Refresh

    Ergebnis: BESTANDEN

3. Ziel: zeigen dass nach einem refresh die  Cookie Lebensdauer 600s beträgt

    Ablauf: es wurden einfach 50 Sessions eröffnet welche 200 erwarten. Diese 50 Sessions (selber Cookie) machen sofort eine neue anfrage (also einen refresh) ebenfals 200 erwartet. darauf hin wurden 50 weitere beantragt um entsprechend zu testen dass der Server jetzt Keine mehr Aktzeptiert (return 503). nach einer 610s Pause werden dan wieder 50 beantragt. diese sollten mit 200 zurückkommen. da die refreshten Cookies eine Lebensdauer von nur 600s haben.

    Test mit Funktion: Cookie_Freigabe_600s_Refresh

    Ergebnis: BESTANDEN

4. Ziel: zeigen dass die Sessions auch dan noch mit ihren Cookies durchkommt wenn andere abgelehnt worden sind.

    Ablauf: es wurden einfach 50 Sessions eröffnet welche 200 erwarten. Diese 50 Sessions (selber Cookie) machen sofort eine neue anfrage (also einen refresh) ebenfals 200 erwartet. darauf hin wurden 50 weitere beantragt um entsprechend zu testen dass der Server jetzt Keine mehr Aktzeptiert (return 503). nach einer 40s Pause versuchen die Ersten 50 Sessions erneut eine Anfrage mit den Cookies die sie am anfang erhalten haben. da es die Selbe session ist und die Cookies bekannt sind müssten sie ohne probleme 200 zurückbekommen.

    Test mit Funktion: Cookie_Test_Refresh_and_noRefresh

    Ergebnis: BESTANDEN

5. Ziel: Testen das dass vermischen von refreshten und nicht refreshten Cookies kein Problem darstellt.


    Ablauf: es wurden einfach 50 Sessions eröffnet welche 200 erwarten. Die ersten 25 dieser Sessions (selber Cookie) machen sofort eine neue anfrage (also einen refresh) ebenfals 200 erwartet. darauf hin wurden 50 weitere beantragt um entsprechend zu testen dass der Server jetzt Keine mehr Aktzeptiert (return 503). nach einer 40s Pause werden dan wieder 50 Sessions beantragt. die ersten 25 davon sollten mit 200 zurückkommen die restlichen 25 mit 503. da die refreschten Cookies eine Lebensdauer von nur 600s haben die nicht refreshten nur eine von 30s und somit bereits abgelaufen sein werden.

    Test mit Funktion: Cookie_Test_Multiple_Refresh

    Ergebnis: BESTANDEN

## Vorgehen Unit-Test im Frontend
Im JavaScript Unit-Test wurden interne Funktionen auf ihre korrekte Funktionalität überprüft. Dafür wurden die Datei utilsSpec.js geschrieben, die verscheidene Funktionen testete.

![](https://drive.google.com/file/d/0By3PXoosvTdRRTNpU2VmTmNkSDQ/view)

## Vorgehen Nutzer-Test im Frontend
Es wurden die verschiedenen Komponenten der Website auf ihre korrekte Funktionalität überprüft. Dafür wurden die meisten Test-Cases geschrieben, um eine möglichst gut Abdeckung zu gewährleisten. Diese Art des Testens wurde so abgewickelt, dass die beschriebenen Test-Cases eine bestimmte Ausgangssituation vorgaben und auch genau beschrieben was der Nutzer zu tun hatte. Zudem wurde ein erwartetes Ergebnis angegeben, welches nach den Tests erreicht sein sollte. Unterschied sich das tatsächliche Ergebnis von diesem, so war der Test nicht bestanden.

## Regressions-Tests
Für die Regressions-Tests wurden folgende Fehler aus den obig erwähnten Test-Cases ausgewählt und zusammengefasst:
* Die nicht anklickbaren Elemente in der Detailansicht
* Die inkorrekte Berechnung des Gesamtpreises im Warenkorb
* Die nicht funktionierenden "Entfernen" Knöpfe im Warenkorb
* Die fehlerhafte Akzeptierung fehlerhafter Eingaben beim Checkout
* Das Fehlen von Öffnungszeiten