## Organization
Wir haben uns intern über ein GitHub Projekt organisiert, indem wir die Aufgaben in Issues aufgeteilt haben und auf einer Roadmap mit Due Date versehen haben. Jeder war für die ihm zugewiesenen Issues und deren Branches verantwortlich. 

## Erste Schritte und Überlegungen
Ganz am Anfang haben wir uns erst überlegt, wie unser Programm strukturiert sein soll. Anschließend haben wir ein UML Diagramm erstellt um uns bei unserer Entwicklung zu unterstützen.
Dazu ist natürlich wichtig welche Aufgaben der Roboter erfüllen muss. (Dazu finden Sie hier mehr. link einfügen!)

[Erster UML-Entwurf für Nodes ](https://www.planttext.com?text=PP3T3SCW38GdO0Slm09H7x99PH6hia9CP9FEN_93GEaBuixdxmIZPTIyBT4vcrb0av5p8Q8PJCfVqge2BgG8LPQ3r0AAjCXAolSTTNw795Mpv9Ada3b9xqSKElM-3I_lQzC0AuVczeLbTiXhoVkjzTtEN-CzQPtd4mz-1HJsxh9ye1y_QJ1SgJvKmOtXt4WobV_z0G00 )

Nachdem wir uns näher mit der Entwicklung beschäftigt haben, sind uns ein paar Aspekte aufgefallen welche von unserem ersten Entwurf angepasst werden mussten. 

[Überarbeiteter UML-Entwurf für Nodes ](https://www.planttext.com?text=RL9HQiCm33s1xo3ojNraHnXbx0JRPoX3IPJKr963ehIKqhjFJfCbAmKRh2U_foVPkq5HTEo2qzY3HYYZQkoWzaAL-iYkn-g8BK7Ma_Z-G781ZZKD6U00VzZL5G47ag52Pf8zv7KySmulhv1DYSoveiAE1F_bUbzbxkRMAbLabHW2oQRC2avrc7uCsJk06XLBauSC9xTWbKxc8eEhPG4ApshXlPM5P72FSbp2csrRYooylS6IVe0VnPBngJd80pMQls-CEkli6Ums3MxcK8i_UMupDnyWDrgH0XkcSnoL88b1RDQX9zlVn568qt7a6ZvHYN5iK4hoEdBhoD14dqNICvl6neKnPzPm9fauTwqFQkWGqgCgXV14Itnxc1pTVIQbcNEsuYGjbWJ8y1NjLrdlAtquUhOXOmV1C-cb9uYYX-XsTiT-uoy0)

## Schwierigkeiten während der Entwicklung
Im Verlauf der Entwicklung der einzelnen Nodes präsentierten sich viele unterschiedliche Herrausforderungen.
Wahrscheinlich die häufigsten Probleme bereiteten merge-Konflikte oder andere git-basierte Fehler. Das liegt daran, dass wir noch recht unerfahren sind was gemeinsame Entwicklung und Versionsmanagement angeht. Dies könnte durch einen strikteren Zeitplan und eine stärkere Trennung der Aufgaben behoben werden. Da wir jedoch häufig im Nachhinein weitere Anpassungen machen mussten überschnitten sich oft die Änderungen von 2 Personen.
Diese Probleme sind jedoch gegen Ende des Projektes immer weniger aufgetreten.

Ein weiteres Problem stellte die Verbindung mit dem Roboter dar, wenn z.B. das Kamerabild lange genug nicht übertragen wurde, ist der Roboter abgestürzt. Jetzt wissen wir, dass dieses Problem hauptsächlich von der Überlastung des Wlan Netzwerkes am Testplatz stammt.
Durch das teilweise überlastete Netzwerk ergaben sich jedoch auch andere Schwierigkeiten. 
Zum einen wird das Zurücklegen von Strecken in Abhängigkeit von der Odometrie sehr ungleichmäßig je schlechter die Verbindung ist. 
Zusätzlich gerät der Roboter manchmal in Situationen, die bei normaler Funktionsweise gar nicht möglich wären, weil die Verzögerung zwischen Datenverarbeitung und Kontrolle, und der Ausführung der Befehle zu groß ist. 
(Dieses Problem kann teilweise durch langsameres Fahren kompensiert werden, jedoch nur bis zu einem gewissen Grad.)

Das Problem bei dem wir am längsten gebraucht haben um es zu finden, war mit der Funktion wait_ros2(duration) verbunden. 
Diese Funktion wird aufgerufen sobald man eine bestimmte Zeit im Programm warten möchte, während der Rest des Programmes weiter läuft. Time.sleep() blockierte leider die Funktion der callbacks o.ä., weswegen wir nach einer anderen Lsung suchten.
Viele Quellen im Internet schlugen vor mit rclpy.spin_once() in einer while-Schleife die Node immer wieder zu spinnen, bis die Zeit abgewartet wurde. 
Das hat auch stets gut Funktioniert, abgesehen davon, dass die Node, in der die Funktion aufgrufen wurde, nicht erneut auf eine von der State Machine geschickten Action reagieren konnte.
Wir haben dann den spin_once() Befehl dann durch einen time.sleep() Befehl ersetzt, welcher anstatt eine Sekunde zu warten 100 mal 0.01 Sekunden wartet. 

(Es hat besonders lange gedauert zu bemerken, dass das der Grunddafür war, dass keine Node 2-mal auf eine action reagierte. Vor allem weil Crosswalk_con mehrfach aufgerufen werden konnte, der Rest jedoch nicht und wir nicht drauf kamen wieso. Es lag daran das Crosswalk_con nie die wait_ros2() funktion genutzt hat. [Nachdem wir den Fehler kurz vor der finalen Abgabe entdeckten waren wir sehr erleichtert] )

