# Cookies

## Variablen:
### cookie_livespan:
Anzahl in Sekunden, die ein Cookie gültig bleibt

### cookie_livespan_verkuerzt = 30
die verkürzte Lebensdauer, die ein Cookie beim erstmaligen Erstellen bekommt(in sec)
Default 30s)
    
### cookie_anzahl_limit:
maximale Anzahl an Cookies, die akzeptiert werden


## Cookie Format:

ein Cookie wird vom Cookiemanager in folgender Form gespeichert:

Cookie = {„cookie_value“: wert ,“exp_date“: wert)

### „cookie_value“: 
ist die CookieID; ist dieselbe Cookie ID, welche auch der Client hat und an den Server schickt
	
### „exp_date“: 
wird nur serverseitig verwendet und in der Cookieliste gespeichert (wenn ein Cookie an den Cookiemanager übergeben wird, ignoriert er das übergebene „exp_date“. Beim Einfügen wird ein Neues erzeugt und beim Vergleich gilt nur der Wert des entsprechenden Cookies aus der internen Cookieliste)

## Idee:
es gibt eine Liste, in der alle Cookies gespeichert werden, die beantragt werden. Diese Liste ist es auch, die entscheidet, ob der Cookie noch gültig ist oder nicht.

Cookies bleiben in der Liste, bis sie wieder gelöscht werden.

Gelöscht wird ein Cookie nur von der Funktion **__inlisteaufraeumen(self)_**.Diese wird dann aufgerufen, wenn ein neuer Cookie in die Liste eingefügt werden soll, jedoch bereits die maximale Anzahl an Cookies in der Liste erreicht ist.
Alle Cookies, deren „exp_date“ überschritten ist, werden dann aus der Liste entfernt.

Die Cookies stellen somit die Sessions dar. Beim Erhalt einer Anfrage vom Clienten wird geprüft, ob der mitgegebene Cookie gültig ist oder nicht. Sollte kein Cookie mitgeliefert werden / der Cookie nicht mehr gültig sein, wird versucht, einen neuen Cookie zu erstellen. Falls der Versuch scheitert, weil die Liste inzwischen voll ist, wird ein Fehler ausgegeben und die Anfrage nicht bearbeitet.


## Zum Erstellen eines Cookies im korrekten Format existieren 2 Funktionen:
### zum Erzeugen eines komplett neuen Cookies:
### createnewCookie(self): 
Es wird ein neuer Cookie im richtigen Format zurückgegeben. Es wird ein zufälliger Wert(derzeit Uhrzeit) als „cookie_value“ gesetzt. Für „exp_date“ wird die aktuelle Uhrzeit + die cookie_livespan gesetzt.

### zum Erzeugen eines Cookies mit bestimmtem „cookie_value“:
### createCookiewithValue(self,cookieValue): 
es wird ein Cookie im richtigen Format erzeugt, jedoch wird cookieValue als „cookie_value“ gesetzt. Für „exp_date“ wird die aktuelle Uhrzeit + die cookie_livespan gesetzt.


## Für die Interaktion stehen 3 Methoden zur Verfügung:
alle drei Methoden implementieren das Job System, um gleichzeitigen Zugriff auf die Cookieliste zu verhindern und testen entsprechend auch, ob der Cookie überhaupt in der Liste ist /sich noch nicht darin befindet.


### insertNewCookie(self,cookie)
Der übergebene Cookie (muss im richtigen Format vorliegen) wird in die Cookieliste eingefügt. Dazu wird erst überprüft, ob noch Platz in der Liste ist. Ist dies der Fall, wird er in die Liste eingefügt und **True** zurückgegeben.
Falls kein Platz mehr in der Liste ist (definiert als *Länge der liste >=  cookie_anzahl_limit*), wird einmal **__inlisteaufraeumen_** aufgerufen.
Dann wird erneut versucht, den Cookie einzufügen. Wenn kein Cookie nach dem Aufruf entfernt wurde (d.h. immer noch *Länge der Liste >= cookie_anzahl_limit*) wird der Cookie nicht in die Liste eingefügt und **False** zurückgegeben.
Um Rechenleistung zu sparen, gibt es eine Begrenzung, wann **__inlisteaufraeumen_** aufgerufen wird. 
Hierzu speichert der Cookiemanager einen Timestamp ab, wann der nächste Cookie frühestens ablaufen wird. Erst wenn dieser Timestamp erreicht ist, wird erneut **__inlisteaufraeumen_** aufgerufen (**__inlisteaufraeumen_** setzt dann einen neuen Timestamp). Neu erstellte Cookies haben eine kürzere Lebensdauer als diejenigen Cookies, welche refresht werden (nutzt **_cookie_livespan_verkuerzt_**)

### refreshCookie(self,cookie)
Derjenige Cookie in der Cookieliste mit dem selben „cookie_value“ wie der übergebene Cookie, bekommt ein neues „exp_date“ gesetzt, bestehend aus der Aktuelle Uhrzeit + cookie_livespan. Dabei wird True zurückgegeben.
Falls der Cookie nicht in der Cookieliste ist, wird versucht, den Cookie in die Liste einzufügen (siehe **_insertNewCookie_**).Es wird dann das Ergebnis dieses Methodenaufrufes zurückgegeben.

### testCookie(self,cookie)
Derjenige Cookie in der Cookieliste mit dem selben „cookie_value“ wie der übergebene Cookie, wird hinsichtlich des „exp_date“‘s untersucht. Dabei wird getestet, ob der Wert „exp_date“ schon erreicht wurde. Falls dies nicht zutrifft, wird *True* zurückgegeben. Falls „exp_date“ bereits erreicht wurde, wird versucht, ein Refresh aufzurufen. Das Ergebnis dieses Aufrufs wird dann zurückgegeben. (siehe **refreshCookie(...)**)



# Job System

## Idee
### Problem:
Jede Anfrage des Clienten wird in einem eigenen Thread abgearbeitet. All diese Threads müssen jedoch auf dieselbe Cookie Liste zugreifen. Dies könnte zu falschem Verhalten führen.
### Lösungsansatz
Es wird ein Job System unter Zuhilfenahme der Queue (von Python mitliefert) implementiert.
Jede Anfrage des Clienten fügt einen Job (Token) in eine Queue ein. Die Queue garantiert, dass sie zwischen allen Threads synchron ist (Monitor-Prinzip). Jeder Thread versucht anschließend, die gesamte Queue abzuarbeiten.
Somit kann es sein, dass ein Thread mehrere Anfragen abarbeitet, während andere gar keine bearbeiten müssen.

## Technische Details

### zu beachten:

wenn ein Job in die Queue gegeben wird, ist er garantiert abgearbeitet sobald **queryabarbeiten()** aufgerufen worden ist.
der Rückgabewert ist im Job in der Variable *"returnwert"* gespeichert und kann anschließend so abgerufen werden.

### die Jobs
ein Job enthält die folgenden Informationen:
* Jobbeschreibung: 

die Jobbeschreibung sagt aus, für welche Aktion der Job steht
* cookie: 

der Job enthält auch den Cookie, für welchen die Aktion ausgeführt werden soll
* Rückgabewert ("returnwert"): 

Hier wird der Rückgabewert der Methode, für die der Job steht, gespeichert. Die Methode, welchen den Job erzeugt hat, kann durch das Abrufen dieser Variable den Rückgabewert erhalten.
* Instanz: 

enthält den Cookiemanager

### Liste der Jobbeschreibungen
* NEUES_COOKIE_EINFUEGEN
* COOKIE_REFRESH
* COOKIE_VALIDATE

### queryabarbeiten()
Diese Funktion nimmt jeden Job aus der Queue und ruft, abhängig von der im Job gespeicherten Jobbeschreibung, die entsprechende Funktion in der gespeicherten Instanz des Jobmanagers aus.
Der Rückgabewert der Methode wird in die Variable *"returnwert"* des Jobs gespeichert.
Diese Funktion implementiert einen Semaphor, um zu garantieren, dass ein Prozess die gesamte Queue abarbeitet und alle darauffolgenden Aufrufe ebenfalls warten, bis diese erste fertig ist.








# Bekannte Probleme:
Wenn der Browser keine Cookies akzeptiert, wird bei jeder neuen Anfrage ein neuer Cookie zugewiesen, d.h. der Browser öffnet eine neue eigene Session. Wenn die Lebensdauer der Cookies zu lange ist, werden sehr schnell die erlaubten 50 Sessions erreicht und die eigene Session wird am Ende selbst blockiert.
Dies wird umgangen, indem für neu erstellte Cookies eine kürzere Lebensdauer gesetzt wird. Eine längere Lebensdauer wird erst durch den ersten Refresh der Session erlaubt. Damit haben Sessions, welche keine Cookies akzeptieren, jedes Mal nur einen kurzlebenden Cookie - dadurch aber auch eine kürzere *Time Out*.