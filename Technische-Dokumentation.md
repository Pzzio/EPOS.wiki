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

# TODO

# 2. Übersicht
## Allgemeiner Planungsablauf
## Kommunikationsprotokolle
## Gedanken zur Website
### Speicherung von Daten
## Gedanken zum Server
### Aufbau
## Gedanken zur Datenbank
### Aufbau
### Speicherung der Daten

Die Datenbank der Anwendung liegt in Form eines JSON Files vor.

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

# 3. Infrastruktur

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