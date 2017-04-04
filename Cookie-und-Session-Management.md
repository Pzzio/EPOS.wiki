# Cookies

## Variablen:
### cookie_livespan:
Anzahl in Sekunden die ein Cookie gültig bleibt
### cookie_anzahl_limit:
maximale Anzahl an Cookies die Akzeptiert werden


## Cookie Format:

ein Cookie wird vom Cookiemanager in folgender Form Gespeichert:

Cookie = {„cookie_value“: wert ,“exp_date“: wert)

### „cookie_value“: 
ist die CookieID ist die selbe cookie ID welche auch der Client hat und an den Server schickt
	
### „exp_date“: 
wird nur serverseitig verwendet und in der Cookieliste gespeichert (wenn ein Cookie an den Cookiemanager übergeben wird ignoriert er das übergebene „exp_date“ beim einfügen wird ein neuer erzeugt und beim Vergleich gilt nur der wert des entsprechenden Cookies aus der Internen Cookieliste.

## Idee:
es gibt eine Liste in der Alle Cookies gespeichert werden die  beantragt werden. Diese liste ist es auch die Entscheidet ob der Cookie noch gültig ist oder nicht.

Cookies bleiben in der Liste bis sie wieder Gelöscht werden.

Gelöscht wird ein Cookie nur von der Funktion _inlisteaufreumen(self) welche wiederum dann aufgerufen wird wenn ein neuer Cookie in die Liste eingefügt werden soll, jedoch bereits die maximale Anzahl an cookies in der Liste ist.
Alle Cookies deren „exp_date“ überschritten ist werden dann aus der Liste entfernt.


## Zum erstellen eines Cookies im Korrekten Format existieren 2 Funktionen:
### zum erzeugen eines komplett neuen Cookies:
### createnewCookie(self): 
es wird ein neuer Cookie im richtigen Format zurückgegeben. Es wird ein zufälliger (derzeit Uhrzeit) wert als „cookie_value“ gesetzt. Und das „exp_date“ ist die aktuelle Uhrzeit + die cookie_livespan

### zum erzeugen eines Cookies mit bestimmtem „cookie_value“:
### createCookiewithValue(self,cookieValue): 
es wird ein Cookie im 	richtigen Format erzeugt jedoch wird cookieValue als „cookie_value“ gesetzt. Und das „exp_date“ ist die aktuelle Uhrzeit + die cookie_livespan


## Für die Interaktion Stehen 3 Methoden zur Verfügung
alle drei Methoden Implementieren das Job System um gleichzeitigen zugriff auf die Cookieliste zu verhindern und Testen entsprechend auch ob der Cookie überhaupt in der Liste ist / noch nicht darin ist.


### insertNewCookie(self,cookie)
wie der Name bereits sagt wird der übergebene Cookie (muss im richtigen Format vorliegen) in die Cookieliste eingefügt. Dazu wird erst überprüft ob noch platz in der Liste ist. Ist dies der Fall wird der Cookie in die Liste eingefügt und True zurückgegeben.
Falls kein Platz mehr in der Liste ist (definiert als Länge der liste >=  cookie_anzahl_limit) wird einmal _inlisteaufreumen aufgerufen.
Dann wird erneut versucht das Cookie einzufügen. Wenn kein cookie entfernt wurde (also Länge der liste immer noch >= cookie_anzahl_limit) wird der Cookie nicht in die Liste eingefügt und Falls zurückgegeben.
Um Rechenleistung zu sparen gibt es eine Begrenzung wann _inlisteaufreumen aufgerufen wird. 
Hierzu speichert der Cookiemanager einen Timestamp ab wann der nächste Cookie frühestens ablaufen wir. Erst wenn dieser Timestamp  erreicht ist wird erneut _inlisteaufreumen aufgerufen (_inlisteaufreumen setzt dann einen neuen Timestamp).

### refreshCookie(self,cookie)
der Cookie in der Cookieliste mit dem selben „cookie_value“ wie der übergebene Cookie bekommt ein neues „exp_date“ nämlich die Aktuelle Uhrzeit + cookie_livespan. Dann wird True zurückgegeben
Falls der Cookie nicht in der Cookieliste ist wird versucht den Cookie in die Liste einzufügen (siehe insertNewCookie) es wird dann das Ergebnis dieses Methodenaufrufes zurückgegeben.

### testCookie(self,cookie)
der Cookie in der Cookieliste mit dem selben „cookie_value“ wie der übergebene Cookie wird hinsichtlich des „exp_date“‘s untersucht. Dabei wird getestet ob das „exp_date“ schon erreicht wurde. Falls noch nicht wird True zurückgegeben. Falls es schon erreicht ist wird versucht ein refresh aufzurufen. Das Ergebnis dieses aufrufs wird dann zurückgegeben. (siehe refreshCookie)














# Bekannte Probleme:
wenn der Browser keine Cookies Aktzeptiert beantragt und bekommt er jedes mal ein neues Cookie => er macht jedes mal eine neue Sesion auf => wenn die lebensdauer der cookies zu lange ist hat er dann ein problem weil diese eine Session alle 50 sessions braucht (und dan am ende selbst auch noch geblockt wird)