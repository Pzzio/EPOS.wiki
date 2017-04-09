# Inhaltsverzeichnis

1. Beschreibung der Geschäftsprozesse
2. Übersicht
    * Allgemeiner Planungsablauf
    * Kommunikationsprotokolle
    * Gedanken zur Website
        * Speicherung von Daten
    * Gedanken zum Server
        * Aufbau
    * Gedanken zur Datenbank
        * Aufbau
		* Interface
        * Speicherung der Daten
3. Infrastruktur
    * Github
    * Entwicklungsumgebungen
    * Debugging Tools
    * Browser
    * notVue.js
    * Ordnerstrukturen (Client, Server, Bilder, JS)
4. Aufbau der Website
    * Startseite
    * Artikelauswahl
    * Artikelansicht
    * Warenkorb
    * Bestellung abschliessen
    * CSS
    * JavaScript
        * Auflistung der Methoden und deren Aufgaben
5. Aufbau des Server
    * Sessions
    * Kommunikation mit der Datenbank

6. Bewertung des Gesamtsystem
7. Abgleich mit dem Petri Netz
8. Inbetriebnahme

# 2. Übersicht
## Allgemeiner Planungsablauf
## Kommunikationsprotokolle
## Gedanken zur Website
### Speicherung von Daten

Die abgerufenen Daten werden im Local Storage abgelegt. Dabei bleibt die JSON Struktur in welcher die Daten auf dem Server liegen beinahe vollständig bestehen (siehe Gedanken zur Datenbank --> Aufbau). Jedoch wird nicht das vollständige JSON-Object hinterlegt, sondern die Value-Lists als eigene Objekte. Dies erleichtert den Zugriff auf einzelne Teile des Datenbestandes.

## Gedanken zur Datenbank
### Aufbau
Die Datenbank der Anwendung liegt in Form eines JSON Files vor.

Bei Abfrage der Datenbank liefert diese ein einziges JSON-Objekt zurück. Dieses enthält die Keys: Articles, Ingredients, Taxes, Shipping Methods, Payment Methods, Customers, Payments und Orders.

Jeder Key hat als Value eine Liste von weiteren Objects welche die eigentlichen Daten enthalten. Dabei ist der Aufbau wie folgt.
* articles:
```JSON
{
      "id": 0,
      "name": "Pizza Margherita",
      "img_url": "/pizzaimg/margherita.png",
      "thumb_img_url": "/pizzaimg/margherita.png",
      "desc": "",
      "base_ingredients": [
        {
          "id": 0
        },
        {
          "id": 1
        }
      ],
      "extra_ingredients": [
        {
          "id": 1 
        }
      ],
      "base_price": 6.90,
      "tax_id": 0
    }
```
* ingredients:
```JSON
{
      "id": 0,
      "name": "Tomaten",
      "thumb_img_url": "/ingredientimg/tomatoes.png",
      "desc": "",
      "price": 0.5,
      "tax_id": 1
    }
```
* taxes:
```JSON
{
      "id": 0,
      "type": "VAT_Type_1",
      "amount": 0.19
    }
```
* shipping_methods:
```JSON
{
      "id": 0,
      "name": "Local Order"
    }
```
* payment_methods:
```JSON
{
      "id": 0,
      "name": "PayPal",
      "location": "/payment/paypal"
    }
```
* customers:
```JSON
{
      "id": 0,
      "type": "Person",
      "email": "jane-doe@xyz.edu",
      "first_name": "Jane",
      "last_name": "Doe",
      "telephone": "(425) 123-4567",
      "address": {
        "addressCountry": "US",
        "addressLocality": "Seattle",
        "addressRegion": "WA",
        "postalCode": "98052",
        "streetAddress": "20341 Whitworth Institute 405 N. Whitworth"
      }
    }
```
* payments:
```JSON
{
      "id": 1,
      "costumer_id": 1,
      "order_id": 1,
      "payment_method_id": 1,
      "date_create": "2012-04-23T18:25:43.511Z",
      "date_finalize": "2012-04-23T18:25:47.725Z",
      "status": "PAYMENT_STATUS_FINALIZED"
    }
```
* orders:
```JSON
{
      "id": 0,
      "costumer_id": 0,
      "payment_id": 0,
      "order_method_id": 2,
      "delivery_tour_id": 0,
      "tos_accepted": true,
      "date_create": "2012-04-23T18:25:43.511Z",
      "status": "ORDER_STATUS_PENDING",
      "articles": [
        {
          "id": 0,
          "pizza_id": 0,
          "name": "Pizza Magerita",
          "thumb_img": "/pizzapics/id",
          "base_price": 1.11,
          "tax_value": 0.19,
          "extra_ingredients": [
            {
              "id": 0,
              "name": "Cheese",
              "base_price": 1,
              "tax_value": 0.07,
              "total_price": 1.07
            }
          ],
          "total_price": 2.39
        }
      ],
      "total_price": 2.39
    }
```
### Interface

Die Daten werden immer als JSON-Data-Object zurückgegeben
```python
class JsonDto:
  def __init__(self, b=None):
    if b:
      self.__dict__ = json.loads(b)

  def serialize(self):
    # TODO; add sanitization & validation
    dct = self.__dict__
    return json.dumps(self.__dict__)

  def from_dict(self, dct):
    self.__dict__ = dct
```

Zum Abruf der Daten stehen die folgenden Python-Funktionen zur Verfügung:

* get_articles
```python
articles = self.primary.articles
    result = JsonDto()
    result.articles = []
    for item in articles:
      intermediate = {}
      intermediate['id'] = item['id']
      intermediate['thumb_img_url'] = item['thumb_img_url']
      intermediate['name'] = item['name']
      result.articles.append(intermediate)
    return result
```

* get_articles_info
```python
articles_info = self.primary.articles_info
    result = JsonDto()
    result.articles_info = articles_info
    return result
```

* get_article_by_id
```python
article = next((article for article in self.primary.articles if article['id'] == int(id)), None)
    if article:
      st = JsonDto()
      st.from_dict(article)
      return st
    return None
```
* get_all_articles
```python
articles = self.primary.articles
    result = JsonDto()
    result.articles = articles
    return result
```

* get_ingredients (siehe get_articles)
* get_ingredients_info (siehe get_articles_info)
* get_ingredients_by_id (siehe get_article_by_id)
* get_taxes_info (siehe get_articles_info)
* get_all_taxes (siehe get_all_articles)
* get_shipping_methods_info (siehe get_articles_info)
* get_all_shipping_methods (siehe get_all_articles)
* get_payment_methods_info (siehe get_articles_info)
* get_all_payment_methods (siehe get_all_articles)

### Speicherung der Daten

Eine Funktion zur Speicherung von Daten ist im derzeitigen Prototyp nicht implementiert.

# 3. Infrastruktur

## Github
Als grobe Orientierung zur Struktur auf GitHub diente folgene Grafik:
![](https://www.movabletype.org/capture/MovableTypeBranchMap.png)

(Quelle: https://www.movabletype.org/capture/MovableTypeBranchMap.png)

Jeder Entwickler entwickelt auf seinem eigenen Development-Branch, schließt ein Entwickler die Arbeit an seinem Feature ab wird dieses auf den allgemeinen Development-Branch gemerged. Nach Ende der Entwicklung wird der Development-Branch als Master-Branch veröffentlicht.

## JavaScript Architektur
Die funktionalen Bausteine der Applikation sind nach ihrer jeweiligen Aufgabe gruppiert und in verschiedenen JaaScript Dateien zusammengefasst.

| JavaScript Datei | Aufgabenbereich |
|------------------|-----------------|
|routing.js|Routing und Seitennavigation|
| httpRequests.js | HTTP Methoden |
| contents.js     | Inhaltsgenerierung für die Seite|
|core.js|Abstraktion der Funktionalitäten der Seite, dient als Schnittstelle zwischen Seite und Logik|

Die logischen Funktionen der JavaScript Komponenten sind hier aufgelistet und genauer beschriben

| Aufgabenbereich | JavaScript Funktion | Beschreibung |
|-----------------|---------------------|--------------|
| Seiteninitialisierung | initMain()    | Es werden in dieser Methode alle relevanten Busines Daten abgefragt und ggf. geladen bzw. aktualisiert. |
| Routing         | setNewUrl()         | Die neu angeforderte URL wird in die HTML5 History eingefügt, wodurch sie dem Browser bekannt gemacht wird. |
| Routing         | forward()           | Die angeforderte URL wird an set NewUrl übergeben und die mit diesem Request asoziierte Seite wird über die entsprechende Methode aufgebaut. |
| Inhaltsgenerierung | goToIndex()      | Es wird der Index Screen aufgebaut, also die Startseite aufgerufen. |
| Inhaltsgenerierung | goToArticles()   | Die Artikelübersicht wird aufgebaut. |
| Inhaltsgenerierung | goToArticleView() | Eine detaillierte Ansicht eines bestimmten Artikels wird aufgebaut. |
| Inhaltsgenerierung | calculateSinglePriceFromCartArticle() | Berechnet den sich ergebenden Gesamtpreis eines Artikels zusammen mit seinen Extrazutaten. |
| Inhaltsgenerierung | updateCartPrice() | Aktualisiert den gegenwärtigen Gesamtpreis im Warenkorb und ebenso die notVue Komponenten. |
| Inhaltsgenerierung | goToCheckout()   | Der Checkout Screen wird aufgebaut, von dem aus man die Bestellung abschließen kann. |
| Inhaltsgenerierung | buildCartFromLocalStorage() | Aus dem im Local Storage gespeicherten Warenkorb wird eine menschlich verständliche Darstellung generiert. |
| Inhaltsgenerierung | priceToString()  | Der mitgegebene Preis wird aus einer Zahl zu einem menschlich leicht lesbaren String geparst. |
| Inhaltsgenerierung | getExtraIngredientsAsString() | Eine übergebene Liste von Zutats-Objekten wird zu einem menschlich lesbaren String geparst. |
| Inhaltsgenerierung | showToasterNotification() | Eine für den Nutzer bestimmte Nachricht wird über eine einschwebende Blase (Toaster) am unteren Bildschirmrand angezeigt. |
| HTTP Requests   | performXhr()        | Diese Funktion agiert als generische Request Schnittstelle zum Server, mit ihr lassen sich alle HTTP Request Methoden ausführen. doGet() und doPost() fungieren hierbei als Wrapper für den jeweiligen Request Typen. |
| HTTP Requests   | doGet()             | Es wird ein HTTP GET Request ausgeführt. Dabei muss die Request URL übergeben werden. Außerdem kann in einer Callback-Action festgelegt werden was geschehen soll, sobald der Request abgeschlossen ist. |
| HTTP Requests   | doPost()            | Es wird ein HTTP POST Request ausgeführt. Dabei muss die korrekte Payload mitsamt der Request URL übergeben werden. Außerdem kann in einer Callback-Action festgelegt werden was geschehen soll, sobald der Request abgeschlossen ist. |
| Warenkorbverwaltung | addToCart()     | Der angegebene Artikel wird in den Warenkorb eingefügt. Sollte er bereits vorhanden sein, wird lediglich seine Anzahl um 1 inkrementiert. |
| Warenkorbverwaltung | removeFromCart() | Der Artikel an der angegebenen Stelle wird aus dem Warenkorb entfernt. Sollte er mehrfach vorhanden sein, wird lediglich seine Anzahl um 1 reduziert. |
| Warenkorbverwaltung | doCheckout()    | Es werden alle für relevanten Daten für den Checkout zusammengefasst und in einem Post Request abgeschickt. |

## core.js
core.js bildet alle Operationen auf der Seite ab und delegiert die Aufgaben weiter an die funktionalen Komponenten. Alle in HTML aufgerufenen Funktionen finden sich in dieser Datei.

## routing.js
Alle Aufgaben, die mit der Navigation zu tun haben, werden in routing.js bearbeitet. Alle Screen-Wechsel werden hier durchgeführt und auch die Initialisierung passiert in dieser Datei. Das Weiterleiten zu einer neuen URI und das Hinzufügen eines neuen HTML5 History States werden in routing.js behandelt.

## contents.js
Die tatsächliche Darstellung der Seiteninhalte wird mit contents.js bewerkstelligt. Darunter fallen zum einen das Parsen von Inhalt zu lesbaren Strings, zum anderen die dynamische Erzeugung von DOM-Elementen. Auch die Verwaltung des Warenkorbes spielt sich in dieser Datei ab.

## httpRequests.js
Die HTTP Requests werden in httpRequests.js implementiert. Die Kommunikation mit dem Backend läuft über diese Funktionen.


## notVue.js
Nach dem bestehenden Pflichtenheft war geplant vue.js zur Implementierung eines dynamischen DOMs zu verwenden. Da es gilt bei der Implementierung der Website keine Frameworks zu verwenden, wurde die Entscheidung getroffen, die Kern-Funktionalität von vue.js in einer eigenen Bibliothek zur Verfügung zu stellen - **notVue.js**. 

Ziel dabei war es die Entwicklung von UI und JS Logik zu trennen, damit die Parteien nicht den Code der anderen kennen müssen um dynamische Inhalte darzustellen.

### notVue Objekt
Alle dynamischen Elemente und Daten der Website werden somit in einem zentralen notVue Objekt gespeichert

Ein Objekt mit Beispieldaten könnte wie folgt aussehen:

```JavaScript
var notVue = new notVue({
    el: '#el',
    data: {
        cost: 50,
        input: 'Fill me'
    }
});
```

### Variablen ersetzen
So kann z.B. eine Variable "cost" im JavaScript erstellt und befüllt werden. Wenn im HTML Code ein Text mit der Formatierung {{cost}} vorkommt, kann dieser mit einem Aufruf von replaceVarsInDOM() durch den Inhalt der Variable ersetzt werden.

```HTML
<h1>Dynamischer Inhalt: {{cost}}</h1>
```

wird somit während der Laufzeit zu

```HTML
<h1>Dynamischer Inhalt: 50.0</h1>
```

Dies soll das Erstellen von dynamischem Inhalt vereinfachen, ohne tiefere JavaScript Kenntnisse zu erfordern.
Zudem wird die Wartbarkeit des HTML Codes erhöht, da alle dynamischen Elemente schon in diesem erkennbar sind.
Logik findet sich ausschließlich in den JavaScript Dateien wieder.

### Dynamische Input Felder
Damit die input Felder der Anwendung automatisch die JS Variablen verändern können, ohne dafür eigene (ggf. fehleranfällige) Logik zu implementieren, besitzt notVue.js die Möglichkeit diesen "nv-model" Attribute zu geben.

Um beispielsweise in eine Variable "cost" im JavaScript zu schreiben, kann man ein input Feld wie folgt anlegen:

```HTML
<input nv-model="cost"></input>
```
## Serverseitige Ordnerstruktur

```
.
+-- Client
|   +-- ingredientimg
|   |   +-- anchovies.png
|   |   +-- artichokes.png
|   |   +-- ...
|   |   +-- tuna.png
|   +-- js
|   |   +-- LocalDatastore.js
|   |   +-- notVue.js
|   |   +-- notVueInstructions.js
|   |   +-- utils.js
|   +-- pizzaimg
|   |   +-- capricciosa.png
|   |   +-- frutti-di-mare.png
|   |   +-- ...
|   |   +-- toskana.png
|   +-- art_background.jpg
|   +-- design.css
|   +-- goback.png
|   +-- index.html
|   +-- ahopping-cart.png
+-- Server
|   |   +-- application_server
|   |   |   +-- app.py
|   |   |   +-- bspJobsystem.py
|   |   |   +-- cookies.py
|   |   |   +-- datastore.py
|   |   |   +-- utils.py
|   |   |   +-- validation.py
|   |   +-- datastore
|   |   |   +-- mimes.json
|   |   |   +-- primary.json
|   |   |   +-- secondary.json
|   +-- footer.html
|   +-- header.html
+-- init_bash.sh
+-- init_cmd.bat
```

# 4. Aufbau der Seite
Die Seite ist als eine Single Page Application (SPA) implementiert, was bedeutet, dass die Seite nicht aus statischen HTML Seiten aufgebaut ist, sondern dynamisch generiert wird.
Technisch gesehen befindet sich ein Nutzer während der Navigation durch die Anwendung stets auf der selben Seite, hat aber den Eindruck selbe stetig zu wechseln. Die Nachfolgenden "Seiten" werden als Screens bezeichnet und sind als die Oberfläche zu verstehen, die der Benutzer zu sehen bekommt und mit welcher er interagiert.
Technisch basiert die SPA immer noch auf einer HTML Seite, der index.html, die bei einem Seitenaufruf normal geladen wird. Mit ihr sind alle Scripts und auch das Style-Sheet eingebunden, welche direkt im Anschluss nachgeladen werden.
Als zentraler Logik-Baustein fungiert die core.js Datei, welche als Schnittstelle zu den weiter unten gelegenen JavaScript Dateien dient. 
Wie bereits erwähnt hat eine SPA keine echte Seitenstruktur mit verschiedenen HTML-Dateien, wie es bei einer klassischen Website der Fall ist. Dennoch soll dem Benutzer der Eindruck vermittelt werden er navigiere auf einer eben solchen Anwendung. Aus diesem Grund verändert sich beim Wechslen des Screens auch die Adressleiste des Browsers, sodass der Eindruck entsteht man habe soeben eine neue Seite aufgerufen. In Wahrheit aber werden die neuen Inhalte durch JavaScript dynamisch erzeugt. Hierfür werden eventuell verwendete Ressourcen wie Bilder über AJAX-Calls nachgeladen.
Eine genauere Erläuterung der Funktionsweise von utils.js findet sich im entsprechenden Abschnitt.

## Startseite (Index Screen)
Dies ist der normale Startpunkt der Applikation, auf die der Benutzer zugreift, sobald er die Anwendung aufruft. Der erste Aufruf dieser Seite liefert den einzigen statischen Inhalt, nämlich die index.html, welche die Links auf alle weiteren, verwendeten Ressourcen beinhaltet.

## Artikel-Übersicht (Articles Screen)
Der Articles Screen bietet eine Gesamtübersicht über alle verfügbaren Produkte. Wenn man mit der Maus über eines der Bilder schwebt, so wird der Name derselben angezeigt.
Wenn man auf das Bild klickt, öffnet sich die zugehörige Detailansicht des Artikels.

## Artikel-Ansicht (Article View Screen)
Nachdem ein bestimmter Artikel aus der Gesamtübersicht ausgewählt wurde, öffnet sich die Detailansicht. Diese beinhaltet nochmals das Bild der Pizza, ihren Namen, ihren Preis, eine Beschreibung und eine Auswahl an verfügbaren Extrazutaten.
Es kann eine Auswahl an Extrazutaten per Checkboxes getroffen werden und die Pizza zum Warenkorb hinzugefügt werden. Sobald dies getan wurde, setzt sich die Auswahl der Extrazutaten zurück und der Vorgang kann von vorne begonnen werden. Alternativ kann man auch über den "Zurück" Knopf zur Artikelübersicht zurückkehren.

## Warenkorb
Der Warenkorb bietet eine Ausnahme zu den restlichen Ansichten, da er nicht über eine eigene Seite verfügt, sondern lediglich ein überlappendes Fenster ist. Der Warenkorb öffnet sich sobald man den Knopf rechts oben klickt.
Das erscheinende Fenster bietet eine Übersicht über alle bisher zum Warenkorb hinzugefügten Pizzen, ihren jeweiligen Extrazutaten, der Anzahl und der resultierenden Preise.
In jeder Zeile gibt es einen Knopf, der einen Artikel aus der entsprechenden Zeile entfernt. Am Kopf des Warenkorbes findet sich ein Knopf, der alle Artikel aus dem Warenkorb entfernt.
Des Weiteren gibt es darüber eine Knopf, der dann den Checkout Screen öffnet.

## Bestellung abschließen (Checkout Screen)
Auf diesem Screen findet sich ein Eingabeformular, welches dazu dient, die persönlichen Daten eines Nutzers aufzunehmen, damit dieser die Bestellung erfolgreich abschließen kann.
Die meisten Felder sind notwendig (lassen keinen unausgefüllten Abschluss zu) und verlangen ein vorgegebenes Format.

## CSS
Da es sich bei dem Projekt um eine Single-Page-Applikation handelt, wurde der Fokus des Designs auf Kontinuität und Gleichheit gesetzt. Um dies zu erreichen wurden die HTML-Tags mit Klassen und IDs versehen, die dafür sorgen, dass das Auftreten einzelner Sektionen und Bereiche immer gleich ist und sich gleich verhält.
Auf jeder der oben genannten Seiten sind Kopf und Fuß des Website-Körpers
und dessen Hintergrundbild identisch. Dies soll den Eindruck vermitteln,
dass sich der Besucher im ganzen Bestellprozess auf ein und derselben Seite befindet.
Demnach werden im CSS Attribute für Klassen erstellt und diese den Tags im HTML zugewiesen.
Die "Vererbung" durch Klassen-Attribute ist bei der Entwicklung einer SPA essentiell.
Dies gilt nicht nur für die einzelnen Bereiche auf der Website, sondern auch für sämtliche Elemente wie Buttons, Listen, Icons, etc.
Die Einteilung der Website erfolgt wie oben beschrieben in Header und Footer. Zwischen diesen Elementen befindet sich die große "article"-Sektion. Sie vererbt den innen liegenden Elementen das Flex-Layout, um es an Breite und Höhe der Sichtfeldes des Browsers anzupassen. Die Elemente innen sind "section"-HTML-Tags und beinhalten je nach Seite Pizza Bilder, Extrazutaten oder Checkout-Formulare.
Durch das gleiche Verhalten dieser Bereiche, kann die SPA und deren Handhabung gut realisiert werden. Außerdem wird der Fokus des Users auf diesen mittleren Bereich gelenkt und durch die identische Handhabung und Gestaltung bis zur Bestellung geführt.

# Technische Details
### Request Mapping
Hier sind alle dediziert gemappten URIs aufgezählt, zusammen mit der dazugehörenden JavaScript Funktion, welche bei einem Aufruf ausgeführt wird. Alle anderen Request URIs resultieren entweder in einer Fehlermeldung oder einer Ausführung der Methode goToIndex().

| Request URI     | HTTP Methode | Ausgeführte JS Methode  |
| --------------- |:------------:| ----------------------- |
| /               | GET          | `goToIndex()`           |
| /articles       | GET          | `goToArticles()`        |
| /article/\<id\> | GET          | `goToArticleView(<id>)` |
| /cart/checkout  | POST         | `doPost()`              |

### Regex für die Formularfelder beim Checkout

| Formular-Feld | Regex                                                                                                  |
| ------------- | ------------------------------------------------------------------------------------------------------ |
| Name          | `^[A-Za-z\u0020\u002D]+$`                                                                              |
| Vorname       | `^[A-Za-z\u0020\u002D]+$`                                                                              |
| E-Mail        | wird von HTML5 überprüft                                                                               |
| Telefon       | `^([\u002B]([0-9]\|[0-9][0-9])\|00([0-9]\|[0-9][0-9])\|001([0-9]\|[0-9][0-9])\|0)[0-9\u0020\u002D\u002F]{3,}`|
| Straße        | `^[A-Za-z\u0020\u002D]+$`                                                                              |
| Hausnummer    | `([1-9][0-9]*(\u002F[1-9][0-9]?\|[A-Za-z])?)$`                                                                               |
| PLZ           | `^[0-9]{4,5}$`                                                                                         |
| Ort           | `^[A-Za-z\u0020\u002D]+$`                                                                              |

# 5. Aufbau des Servers

Der Server besteht aus den folgenden Hauptkomponenten: 
* **Multithreaded HTTP Endpoint**
* **HTTP Request Handler**
* **Business Data Operator**
* **Datastore**
* **Cookiemanager**
* **RequestValidator**
	
## HTTP Endpoint

Der **`HTTP Endpoint`** ist eine Erweiterung des `http.server (legacy: BaseHttpServer)` Frameworks.
Bei der Erweiterung handelt es sich um eine Multithreading Funktionalität.
Dabei wird bei einer blockierenden Anfrage eines Clients der restliche Betrieb nicht blockiert.
Dem HTTP Endpoint wird ein `Custom Request Handler` übergeben, an welchen die Anfragen delegiert werden.

## HTTP Request Handler

Bei dem **`HTTP Request Handler`** handelt es sich um eine Erweiterung des `http.server.BaseHTTPRequestHandler`.
Der Request Handler ist der zentrale Verarbeitungspunkt der Server-Anwendung.
Die primäre Unterscheidung der zu verarbeitenden Anfrage erfolgt anhand der `HTTP Request Method`.
Für jede HTTP Request Method wird eine Fallunterscheidung vorgenommen, um dann die respektive Methode im Request Handler aufzurufen.

### Informationen der Anfrage
Dabei erfolgt eine Extraktion der zur Identifikation der Business-Operation notwendigen Informationen.
Bei den Informationen der Anfrage handelt es sich um:
* den HTTP-Header **Content-Type**, welcher *statische Ressourcen-Anfragen* und *API-Anfragen* unterscheidet
* den HTTP-Header **Path**, welcher den Pfad der statischen Ressource oder die angefragte API Funktion darstellt
* den HTTP-Header **If-None-Match**, sofern präsent, beinhaltet einen eindeutigen Wert einer vom Client geschachteten Ressource
* den HTTP-Header **Cookie**, sofern präsent, beinhaltet einen dem Client zugeordneten Cookie, um eine User-Session zu assoziieren
* den HTTP-Body mit der Datenfracht

### Fallunterscheidung
Die Strategie ist die Fallunterscheidung anhand verschiedener Priorisierungen der Informationen durchzuführen.
* Der **Content-Type** stellt die initiale Fallunterscheidung, ob *API-Call* oder *statische Ressourcen-Anfrage*, dar.
* Der **Path** entscheidet über den Aufruf des *respektiven API-Calls* oder der *statisches Resource*.

### If-None-Match-Wert
Der **`If-None-Match Wert`** stellt einen dem Client bekannten **ETag** Wert dar, welcher bei der initialen Anfrage des Datensatzes vom Server geliefert wird.
Dadurch kann bei unterschiedlicher Version  der Ressource ein Update vom Client erkannt bzw. vom Server signalisiert werden.
Sollte der Client eine ältere Revision (`ETag`) in der Anfrage übermitteln, sendet der Server die neue Version inklusive der neuen Revisionsnummer. 

### Cookie
Der **`Cookie`** wird zur Identifizierung der Sitzung verwendet und wird in jedem Fall, API-Call und statische Ressourcen-Anfragen, geprüft und verarbeitet.

Näheres im Punkt 6. Cookie und Session Management.
 
### HTTP-Body
Der **`HTTP-Body`** wird ausschließlich bei dem Auschecken des Warenkorbs verarbeitet.
Dort befindet sich ein vom Client übermittelter JSON Datensatz mit einer Anfrage zur Bestellungsinitiierung.
Dieser Datensatz beinhaltet alle nötigen Informationen für eine vollständige Bestellung.

Bei der Versorgung des Clients mit statisch angefragten Resourcen, werden diese anhand des Pfades vom Dateisystem geladen.
Bei der Versorgung des Clients mit dynamischen Daten von den API-Calls, wird anhand des Pfades der API-Call identifiziert und aufgerufen.

## Request Handler
Der **`Request Handler`** greift über den Business Data Operator auf die nötigen API-Call Daten.
Es wird ein implizites Caching-System verwendet, um Daten der API-Calls als auch die Daten statischen Ressourcen dem Client offline zur Verfügung zu stellen.
Ziel dieser Strategie ist es die Serverlast i.V.m. dem Session-system **minimal** zu halten.

API-Calls werden stets mit einem benutzerdefinierten *Content-Type* empfangen und übermittelt.
Bei jeder Anfrage auf statische Ressourcen wird vorerst überprüft, ob diese sich auf dem Dateisystem befinden.
Sollte die statische Ressource oder der API-Call nicht gefunden werden, so wird dem Client eine `NOT_FOUND-Rückmeldung` geliefert.

## Busines Data Operator

Bei dem **`Business Data Operator`** handelt es sich um ein **High-Level Object** zur Bereitstellung der allgemeinen Businessdaten der speziellen API-Calls.
Dabei werden einige gekapselte Methoden zur Verfügung gestellt, welche als primäre Schnittstelle auf den Zugriff der Persistenz dient.
Vorgesehen ist es, dass der Business Data Operator eine zentrale Stelle zur *Validierung* und *benutzerdefinierten Verarbeitung der Daten der Persistenz* darstellt.
Der Business Data Operator greift dabei unmittelbar auf das Persistenz-Objekt (Datastore) zu.

## Datastore

Der **`Datastore`** stellt die tatsächliche Implementierung der Persistenz dar. Dabei wird intern ein endgültiger Speicher aggregiert und gebunden.
Es werden ausschließlich JSON Datensätze i.V.m. einer Datei auf dem Filesystem behandelt.

Das **_Utility Object `JsonDto`_** (JavaScript Object Notation Data Transfer Object) stellt eine substanzielle Brücke zur Bearbeitung und Behandlung von JSON Datensätzen dar.
Das `JsonDto` wird vom Datastore für alle klassifizierten Datenobjekte verwendet.

Der Datastore bezieht sich auf zwei Dateien im Dateisystem.
Die *primäre Datei* ist für idempotente API-Operationen vorgesehen. Hier finden exklusive Leseoperationen statt.
Die *sekundäre Datei* ist ausschließlich für nicht-idempotente API-Operationen vorgesehen. Hier findet exklusiv das Einfügen neuer Bestellungsdatensätze statt.

Bei der Initialisierung wird der der Inhalt der beiden Dateien in den Heap geladen.
Damit sind Änderungen am *primären Datensatz* währen der Serverlaufzeit für die Anwendung unwirksam.

Der *sekundäre Datensatz* wird mit jedem validen Bestellungseingang mit dem Datensatz des Bestellungseingangs ergänzt.
Da der HTTP Endpunkt eine Multithreading Funktionalität aufweist, muss das Schreiben auf das Dateisystem hier synchronisiert werden.
Dazu wird in trivialer Mechanismus für ein *FIFO Scheduling* der Schreiboperationen eingesetzt.

## Cookiemanager

Bei dem **`Cookiemanager`** handelt es sich um eine Hilfseinheit zur Realisierung des Session-Managements.
Dabei passiert jede HTTP Anfrage den Cookiemanager um die Lastbegrenzung durchführen zu können.

Der Cookiemanager entscheidet über das Erstellen, Assoziieren und Abbauen der Kundensitzungen.

Bei maximaler Serverlast erhalten neue, unbekannte Clients die Meldung einer Nicht-Verfügbarkeit des Dienstes.

Näheres dazu im Punkt 6. Cookie und Session Management

### Serverlast Grenze
Bezüglich der Garantie der Einhaltung der Serverlast Grenze kann nach aktuellster Erkentnnis keine absolute Gewährleistung stattfinden.
* Das **Kernproblem** besteht in der Identifikation der Endpunkte. Die IP-Adresse der Kunden kann nicht als eindeutige Identifikation der Endgeräte bzw. Endbenutzer verwendet werden, dabei spielen Techniken wie PAT eine große Rolle. Die Cookies können lediglich als *schwache virtuelle Identifikationsmethode* verwendet werden, um bei normaler Benutzung die Serverlast Grenze zu gewährleisten.
Ein gezielter Angriff ist durch den Server nicht erkennbar.

## RequestValidator

Der **`Extra Request Validator`** stellt eine Funktion für den API-Call, um den Warenkorb auszuchecken.
Dabei wird die Datenfracht der Anfrage auf valide Artikel und Extrazutaten und einen korrekt errechneten Gesamtpreis überprüft.
Dadurch wird sichergestellt, dass die Bestellung auch tatsächlich mit den internen Datensätzen der Serverapplikation übereinstimmt.

**In der Prototypphase wird noch keine serverseitige Validierung der Kundendaten durchgeführt.**

# 6. Cookie und Session Management

# Cookies

## Variablen:
### cookie_lifespan = 600
Anzahl in Sekunden, die ein Cookie gültig bleibt

### cookie_lifespan_short = 30
die verkürzte Lebensdauer, die ein Cookie beim erstmaligen Erstellen bekommt(in sec)
Default 30s)
    
### cookie_count_limit = 50
maximale Anzahl an Cookies, die akzeptiert werden


## Cookie Format:

ein Cookie wird vom Cookiemanager in folgender Form gespeichert:

Cookie = {„cookie_value“: wert ,“exp_date“: wert)

### „cookie_value“: 
ist die CookieID; ist dieselbe Cookie ID, welche auch der Client hat und an den Server schickt
	
### „exp_date“: 
wird nur serverseitig verwendet und in der Cookieliste gespeichert (wenn ein Cookie an den Cookiemanager übergeben wird, ignoriert er das übergebene „exp_date“. Beim Einfügen wird ein Neues erzeugt und beim Vergleich gilt nur der Wert des entsprechenden Cookies aus der internen cookie_list)

## Idee:
es gibt eine Liste, in der alle Cookies gespeichert werden, die beantragt werden. Diese Liste ist es auch, die entscheidet, ob der Cookie noch gültig ist oder nicht.

Cookies bleiben in der Liste, bis sie wieder gelöscht werden.

Gelöscht wird ein Cookie nur von der Funktion **_clear_list(self)**.Diese wird dann aufgerufen, wenn ein neuer Cookie in die Liste eingefügt werden soll, jedoch bereits die maximale Anzahl an Cookies in der Liste erreicht ist.
Alle Cookies, deren „exp_date“ überschritten ist, werden dann aus der Liste entfernt.

Die Cookies stellen somit die Sessions dar. Beim Erhalt einer Anfrage vom Clienten wird geprüft, ob der mitgegebene Cookie gültig ist oder nicht. Sollte kein Cookie mitgeliefert werden / der Cookie nicht mehr gültig sein, wird versucht, einen neuen Cookie zu erstellen. Falls der Versuch scheitert, weil die Liste inzwischen voll ist, wird ein Fehler ausgegeben und die Anfrage nicht bearbeitet.


## Zum Erstellen eines Cookies im korrekten Format existieren 2 Funktionen:
### zum Erzeugen eines komplett neuen Cookies:
### create_new_cookie(): -Static-
Es wird ein neuer Cookie im richtigen Format zurückgegeben. Es wird ein zufälliger Wert(derzeit Uhrzeit) als „cookie_value“ gesetzt. Für „exp_date“ wird die aktuelle Uhrzeit + die cookie_lifespan gesetzt.

### zum Erzeugen eines Cookies mit bestimmtem „cookie_value“:
### create_cookie_with_value(cookieValue): -Static-
es wird ein Cookie im richtigen Format erzeugt, jedoch wird cookieValue als „cookie_value“ gesetzt. Für „exp_date“ wird die aktuelle Uhrzeit + die cookie_lifespan_short gesetzt.

### zum ausgeben des "cookie_value" aus einem Cookie
### get_cookie_value(cookie):
gibt einfach den "cookie_value" des Cookies aus.


## Für die Interaktion stehen 3 Methoden zur Verfügung:
alle drei Methoden implementieren das Job System, um gleichzeitigen Zugriff auf die Cookieliste zu verhindern und testen entsprechend auch, ob der Cookie überhaupt in der Liste ist /sich noch nicht darin befindet.


### _insert_new_cookie(self,cookie)
Der übergebene Cookie (muss im richtigen Format vorliegen) wird in die cookie_list eingefügt. Dazu wird erst überprüft, ob noch Platz in der Liste ist. Ist dies der Fall, wird er in die Liste eingefügt und **True** zurückgegeben.
Falls kein Platz mehr in der Liste ist (definiert als *Länge der liste >=  cookie_count_limit*), wird einmal **_clear_list** aufgerufen.
Dann wird erneut versucht, den Cookie einzufügen. Wenn kein Cookie nach dem Aufruf entfernt wurde (d.h. immer noch *Länge der Liste >= cookie_count_limit*) wird der Cookie nicht in die Liste eingefügt und **False** zurückgegeben.
Um Rechenleistung zu sparen, gibt es eine Begrenzung, wann **_clear_list** aufgerufen wird. 
Hierzu speichert der CookieManager einen Timestamp ab, wann der nächste Cookie frühestens ablaufen wird. Erst wenn dieser Timestamp erreicht ist, wird erneut **_clear_list** aufgerufen (**_clear_list** setzt dann einen neuen Timestamp). Neu erstellte Cookies haben eine kürzere Lebensdauer als diejenigen Cookies, welche refresht werden (nutzt **_cookie_lifespan_short**)

### refresh_cookie(self,cookie)
Derjenige Cookie in der cookie_list mit dem selben „cookie_value“ wie der übergebene Cookie, bekommt ein neues „exp_date“ gesetzt, bestehend aus der Aktuelle Uhrzeit + cookie_lifespan. Dabei wird True zurückgegeben.
Falls der Cookie nicht in der cookie_list ist, wird versucht, den Cookie in die Liste einzufügen (siehe **_insert_new_cookie**). Es wird dann das Ergebnis dieses Methodenaufrufes zurückgegeben.

### test_cookie(self,cookie)
Derjenige Cookie in der cookie_list mit dem selben „cookie_value“ wie der übergebene Cookie, wird hinsichtlich des „exp_date“‘s untersucht. Dabei wird getestet, ob der Wert „exp_date“ schon erreicht wurde. Falls dies nicht zutrifft, wird *True* zurückgegeben. Falls „exp_date“ bereits erreicht wurde, wird versucht, ein Refresh aufzurufen. Das Ergebnis dieses Aufrufs wird dann zurückgegeben. (siehe **refresh_cookie(...)**)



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

wenn ein Job in die Queue gegeben wird, ist er garantiert abgearbeitet sobald **process_jobs()** aufgerufen worden ist.
der Rückgabewert ist im Job in der Variable *"return_value"* gespeichert und kann anschließend so abgerufen werden.

### die Jobs
ein Job enthält die folgenden Informationen:
* job_description: 

die Jobbeschreibung sagt aus, für welche Aktion der Job steht
* cookie: 

der Job enthält auch den Cookie, für welchen die Aktion ausgeführt werden soll
* return_value ("returnwert"): 

Hier wird der Rückgabewert der Methode, für die der Job steht, gespeichert. Die Methode, welchen den Job erzeugt hat, kann durch das Abrufen dieser Variable den Rückgabewert erhalten.
* instance: 

enthält den CookieManager

### Liste der Jobbeschreibungen
* NEUES_COOKIE_EINFUEGEN
* COOKIE_REFRESH
* COOKIE_VALIDATE

### process_jobs()
Diese Funktion nimmt jeden Job aus der Queue und ruft, abhängig von der im Job gespeicherten Jobbeschreibung, die entsprechende Funktion in der gespeicherten Instanz des CookieManagers aus.
Der Rückgabewert der Methode wird in die Variable *"return_value"* des Jobs gespeichert.
Diese Funktion implementiert einen Semaphor, um zu garantieren, dass ein Prozess die gesamte Queue abarbeitet und alle darauffolgenden Aufrufe ebenfalls warten, bis diese erste fertig ist.








# Bekannte Probleme:
## Browser akzeptiert keine Cookies
Wenn der Browser keine Cookies akzeptiert, wird bei jeder neuen Anfrage ein neuer Cookie zugewiesen, d.h. der Browser öffnet eine neue eigene Session. Wenn die Lebensdauer der Cookies zu lange ist, werden sehr schnell die erlaubten 50 Sessions erreicht und die eigene Session wird am Ende selbst blockiert.
Dies wird umgangen, indem für neu erstellte Cookies eine kürzere Lebensdauer gesetzt wird. Eine längere Lebensdauer wird erst durch den ersten Refresh der Session erlaubt. Damit haben Sessions, welche keine Cookies akzeptieren, jedes Mal nur einen kurzlebenden Cookie - dadurch aber auch eine kürzere *Time Out*.
## erstellen der Cookie ID
derzeit wird die CookieID nur als aktuelles Time Element + einen Random wert erzeugt. theoretisch ist es also möglich das 2 Clients den selben Cookie erhalten jedoch ist diese warscheinlichkeit verschwindend gering.
sie müssten innerhalb der selben milli Sekunde anfragen und dan auch den selben wert bei random.random() erhalten.
sollte dies jedoch eintreten entstehen keine Einschränkungen für den Nutzer. da die Cookies ausschließlich zur Last begrenzung dienen und keine für den Kunden sichtbare webseiten Funktion haben.
in diesem fall währe es jedoch denkbar das mehr als die 50 sessions gleichzeitig offen sind.