# Prototyp Pizzaservice

In dieser Aufgabe sollen Teile Ihres in Software Engineering 1 spezifizierten Pflichtenhefts Pizzaservice unter technischen Vorgaben entwickelt werden. 
Optimalerweise finden Sie sich in den Gruppen der Pflichtenheftbearbeitung zusammen. 
Sollte dies nicht möglich sein, nehmen Sie bitte Kontakt mit Ihrem Dozenten auf. 
Ihre Aufgabenlösung soll neben der Implementierung auch eine technische Dokumentation enthalten.

Ihre Lösung soll den Bestellprozess über das Internet vollständig implementieren.
Hierzu gehört die Darstellung der Produkte, die Zusammenstellung der gewählten Artikel, die Übertragung der Bestellung an den Pizzaservice, die Lastbegrenzung auf 50 gleichzeitige Benutzer und die Speicherung der Bestellung in einer einfachen Datenbank. Die Datenbank wirddurchzwei Textdateien emuliert.
Gehen Sie zur Bearbeitung der Aufgabe folgendermaßen vor:

1. Wählen Sie die zur Aufgabenlösung notwendigen Prozesse ausIhrem Pflichtenheft aus und dokumentieren Sie diese Auswahl.
1. Entwickeln und dokumentieren Sie für jeden Prozess ein technisches Lösungskonzept.
1. Implementieren Sie allein 1. gewählten Prozesse in einer Gesamtlösung. Dokumentieren Sie für jeden Prozess, woman seine Implementierung in der Gesamtlösung findet. Eine gute Softwarearchitektur trennt die Implementierung der Prozesse von den verwendeten Technologien. Eine Vermischung von Prozess und Technologie führt zu Punktabzug in der Bewertung.
1. Weisen Sie in der technischen Dokumentation nach, dass Ihre Implementierung auch dem modellierten Petri-Netz aus Software Engineering 1 entspricht oder begründen Sie die Notwendigkeit einer Abweichung Ihrer Implementierung.
1. Dokumentieren Sie die Inbetriebnahme Ihrer Lösung und die Bedienung durch den Anwender. Beachten Sie, dass Ihre Lösung auf einen RaspberryPi installiert werden soll. Eine Bindung an Windows führt in der Bewertung zu Punktabzug.






Bekannte Probleme:
wenn der Browser keine Cookies Aktzeptiert beantragt und bekommt er jedes mal ein neues Cookie => er macht jedes mal eine neue Sesion auf => wenn die lebensdauer der cookies zu lange ist hat er dann ein problem weil diese eine Session alle 50 sessions braucht (und dan am ende selbst auch noch geblockt wird)