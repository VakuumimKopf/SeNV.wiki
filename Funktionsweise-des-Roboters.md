## Zu bewältigende Aufgaben

1. Spur der (schwarz-weißen) Fahrbahn verfolgen
2. Bei Rot an Ampel halten, bei Grün weiter fahren
3. Objekt umfahren 
4. Bei einem Parkschild in freie Parklücke einparken
5. Spurverfolgung bei erschwerten Bedingungen 
6. Überqueren einer Kreuzung entsprechend eines von 3 Schildern
7. Vor Fußgängerüberweg für Fußgänger halten

### Spurverfolgung
Die Spurverfolgung wird in der lane_detect Node realisiert. Als Eingabe bekommt diese Node das rohe Bild des Roboters. Dieses wird dann durch folgende Pipeline verarbeitet:

![Lane Pipeline](https://uml.planttext.com/plantuml/png/RLHDYzim4BtxLmmBFGPA2pquK3RxaLreovOMSkXDYYVsDFBOZAI4flIVzAVqjd-i8zbE3Bkvn9BUpBnvywHh7uo4sBeYK708D-Ig0ueHYnGYrtxnbNfqn5WK6LeKPSA0CnNoikXrYm9r35URJkQHL_2x0FsL3sAY3t67lFZKiK82eIXWEHxhgIV3SEEYZ7ktXlaNt5SrmXq6tAO2o-9FCI-tYhk0vEQLdYmACdnu-mQCzTk6aJB9VFWDVG1YU0-FdT2fus2qtrN6KGW8PaY8kLAvVludy1Cr_e8193wXKq3v6Ei6LgxMLA5femV3H-HSRKvoJIxaPcTgnBwdpBD20PIzzXfqzPcOz8_DjYap5601A_QgLdrPMnq2LpdqIsBj-iXx9PysXWmJTl5nIjcf493h8koCqmxXY9Fytxiy3zrJRLA_Ca4J4wYHJHmqo8LFKJNG3vHoLkWXe-ICEdHJhan1eyPbZjHqiHt9ML6tPC0kIpLDQuDY7P9Dcavz66w6tlsaYtwfDVUQEEg1uBRH5B0sZLZJi1jh7v7yQxgq55BX6eMundPA-bAZvxzMg8QH4BmR5HeoZCbsoIys6UvStsAjlPvYZI_C-oDwqxRQVXBtx8sR73ubrtbiS1-wGIzbYSdHOUHqxvMWL9dENPHjCthK7wOO-qe4IPLCZADvqhrMt_k1-ApUB5Q9boiLHAtQ61qHw_4bMg7w6cGpCpp5qCUGPs5H-SYWLpgQDD7hx_IYBVKnwVhYMiURtfx_)

Hierbei sind vor allem zu bemerken, dass die vor der Filterung erkannten Linien möglichst viele sein sollten, da so das System am besten arbeiten kann. Es sollten also möglichst helle Lichtbedingungen herrschen, da sonst Linien falsch erkannt werden könnten.
Ein Problem der Performance durch zu viele Vergleiche zwischen den einzelnen Linien haben wir dadurch gelöst, die Linien erst mit einem sehr einfachen, aber ungenauen Algorithmus zu Gruppieren. Erst danach werden innerhalb der Gruppen mit einem genaueren, aber aufwändigeren Algorithmus verglichen, um weniger Vergleiche zu erzielen. 
Der Ouput Array mit den Mittellinien, wird am Ende immer gepublished auf einem eigenen Topic. Diese wird von dem Driver subscribed und auf Bedarf in Fahrlogik umgewandelt. 

### Ampel
Wenn eine Ampel in einem bestimmten Bereich, rechts des Roboters, grün anzeigt, fährt er los und die anderen Routinen können beginnen. Das Grün muss dabei in einem spezifischen Farbbereich liegen und einen festgelegten Anteil des Bildes ausmachen. Man kann die Ampelerkennung mittels der Variable "green_seen" in Zeile 33 in state_machine.py an- oder ausschalten. 
### Hindernis Umfahren
Wird ein Hindernis erkannt, so wird die betreffende Aktion initialisiert und der Roboter stoppt, um sich zu vergewissern, ob sich das Hindernis auf der Fahrbahn befindet. Sofern ein Hindernis auf der Spur ist, dann wechselt der Bot die Spur. Dies erfolgt durch eine 90°-Wendung nach links, gefolgt von einer geraden Fortsetzung der Fahrt in Richtung des Hindernisses. Anschließend wird eine weitere 90°-Wendung nach rechts ausgeführt. In der Folge wird der Roboter, solange das Hindernis mit dem Laserscanner erfasst wird, parallel zu diesem fortbewegt. Schlussendlich vollzieht er eine erneut den Spurwechsel, welche den Abschluss der Aktion markiert.
### Schilderkennung
Die Schilderkennung wird durch ein selbst trainiertes YoloV8 Model durchgeführt. Dafür wurde zuerst auf der Website Roboflow eine Datenbank mit gelabelten Daten erstellt. Diese wurden dann genutzt um das Model zu trainieren. Eine Anleitung zu YoloV8 finden Sie unter https://docs.ultralytics.com/de/models/yolov8/ . Um die Schilder mit noch weniger Störungen erkennen zu können, wurde nach dem Erkennen durch das Model ein Filter auf die Größe des erkannten Schildes und dessen Konfidenz angewandt. So werden nur Schilder mit mindestens 85% Konfidenz und einer Größe von 40px tatsächlich verwendet. 
### Parken
Wird ein Parkschild erkannt, wird eine Aktion initialisiert welche von der Node park_con verarbeitet wird. 
Zuerst wird der Fahrbahnmarkierung gefolgt bis in einem 4° breiten Kegel rechts neben dem Roboter (88°-92°) ein Objekt (das Parkschild) durch den Laserscan erkannt wird .
Anschließend wird für eine festgelegte Distanz der Spur gefolgt (Distanz mit Odometrie gemessen), bis der Roboter mittig neben der ersten Parklücke steht. Der Roboter hält an und wartet 1 Sekunde damit die callbacks genug Zeit haben die Daten zu verarbeiten. Es werden zuerst die hinteren Ecken der Lücke mit einzelnen Strahlen des Laserscanners auf Obejkte überprüft. Anschließend werden immer breitere Kegel, mit abnehmender Distanz gescannt um die Parklücke möglichst genau abzutasten.
Wurde in einem der Kegel (oder Strahlen in der Ecke) ein Objekt erkannt wird die Variable für diese Parklücke auf "taken" gesetzt.
Bleibt die Variable = "empty" dreht sich der Roboter um 90° und fährt anschließend in die Parklücke. Nach einigen Sekunden Wartezeit fährt er wieder Rückwärts heraus, dreht sich nach links um wieder der Spur folgen zu können und die Park_con node übergibt zurück an die State Machine.

Für alle anschließenden Parklücken funktioniert der Prozess analog, nur ist die erste Distanz die zurückgelegt wird, um mittig neben der Lücke zu stehen, etwas geringer.

### Kreuzung
Sobald eines der 3 Kreuzungsschilder erkannt wurde, gibt die state_machine an die intersection_com Node und überträgt gleich in der Action, als Zusatzinformation das erkannte Schild. Intersection_con fährt zunächst weiter mit Linienverfolgung aktiviert auf das Kreuzung zu, und schaut ständig auf das aktuell erkannte Schild und ob dieses noch mit dem Übergebenen übereinstimmt. Sollte das nicht mehr der Fall sein wird ein Counter erhöht. Dieser Counter dient als Schutz falls die Bilderkennung einen Fehler gemacht hat und wird immer zurückgesetzt, wenn das übergebene Schild wieder erkannt wurde. In dem Moment in dem der Counter 3 erreicht, geht intersection_con davon aus, dass der Roboter am Kreuzungsschild vorbei gefahren ist und sich nun auf der Kreuzung befindet. Je nach am Anfang übergebenem Schild geht er in den entsprechenden Modus und führt eine feste Abfolge von Fahrbefehlen aus. Am Ende schaltet er wieder auf Linienverfolgung und beendet die Action und übergibt wieder an die state_machine.


### Fußgängerüberweg
Sobald ein Fußgängerüberwegsschild erkannt wurde, wird von der State Machine eine Action aufgerufen, welche von der crosswalk_con Node verarbeitet wird.
Während crosswalk_con läuft zusätzlich zu dem Modell, welches die Schilder erkennt, ein weiteres für die Erkennung der "Fußgänger".
Sobald ein Fußgänger zum Ersten mal erkannt wird, hält der Roboter an und speichert den Mittelpunkt des erkannten Kastens als Startposition.
Jetzt wird ein threshold berechnet welcher der Distanz entspricht, die der fußgänger zurücklegen muss um den Zebrastreifen zu überqueren.
Der Threshold ist der Abstand der Box zur Bildmitte in Pixeln + 75 Pixel (Threshold = |Startposition-Bildbreite/2| + 75). 
Sobald der Roboter hält kann der Fußgänger überqueren, und seine Position wird getracked. Ist die  Differenz zwischen der Startposition und der aktuellen Position des Fußgängers größer als der Threshold, fährt der Roboter los und übergibt zurück an die State Machine.
Alternativ fährt der wieder Roboter los, wenn der Fußgänger nicht mehr im Bild ist.

