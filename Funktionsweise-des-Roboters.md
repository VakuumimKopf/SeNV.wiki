## Zu bewältigende Aufgaben

1. Spur der (schwarz-weißen) Fahrbahn verfolgen
2. Bei Rot an Ampel halten, bei Grün weiter fahren
3. Objekt umfahren 
4. Bei einem Parkschild in freie Parklücke einparken
5. Spurverfolgung bei erschwerten Bedingungen 
6. Überqueren einer Kreuzung entsprechend eines von 3 Schildern
7. Vor Fußgängerüberweg für Fußgänger halten

### Spurverfolgung

### Ampel

### Hinderniss Umfahren
Wird ein Hindernis erkannt, so wird die betreffende Aktion initialisiert und der Roboter stoppt, um sich zu vergewissern, ob sich das Hindernis auf der Fahrbahn befindet. Sofern ein Hinderniss auf der Spur ist, dann wechseselt der Bot die Spur. Dies erfolgt durch eine 90°-Wendung nach links, gefolgt von einer geraden Fortsetzung der Fahrt in Richtung des Hindernisses. Anschließend wird eine weitere 90°-Wendung nach rechts ausgeführt. In der Folge wird der Roboter, solange das Hindernis mit dem Laserscanner erfasst wird, parallel zu diesem fortbewegt. Schlussendlich vollzieht er eine erneut den Spurwechsel, welche den Abschluss der Aktion markiert.
### Schilderkennung

### Parken
Wird ein Parkschild erkannt, wird eine Aktion initialisiert welche von der Node park_con verarbeitet wird. 
Zuerst wird der Fahrbahnmarkierung gefolgt bis in einem 4° breiten Kegel rechts neben dem Roboter (88°-92°) ein Objekt (das Parkschild) durch den Laserscan erkannt wird .
Anschließend wird für eine festgelegte Distanz der Spur gefolgt (Distanz mit Odometrie gemessen), bis der Roboter mittig neben der ersten Parklücke steht. Der Roboter hält an und wartet 1 Sekunde damit die callbacks genug Zeit haben die Daten zu verarbeiten. Es werden zuerst die hinteren Ecken der Lücke mit einzelnen Strahlen des Laserscanners auf Obejkte überprüft. Anschließend werden immer breitere Kegel, mit abnehmender Distanz gescannt um die Parklücke möglichst genau abzutasten.
Wurde in einem der Kegel (oder Strahlen in der Ecke) ein Objekt erkannt wird die Variable für diese Parklücke auf "taken" gesetzt.
Bleibt die Variable = "empty" dreht sich der Roboter um 90° und fährt anschließend in die Parklücke. Nach einigen Sekunden Wartezeit fährt er wieder Rückwärts herraus, dreht sich nach links um wieder der Spur folgen zu können und die Park_con node übergibt zurück an die State Machine.

Für alle anschließenden Parklücken funktioniert der Prozess analog, nur ist die erste Distanz die zurückgelegt wird, um mittig neben der Lücke zu stehen, etwas geringer.

### Kreuzung

### Fußgängerüberweg
Sobald ein Fußgängerüberwegsschild erkannt wurde, wird von der State Machine eine action aufgerufen, welche von der crosswalk_con Node verarbeitet wird.
Während crosswalk_con läuft zusätzlich zu dem Modell, welches die Schilder erkennt, ein weiteres für die Erkennung der "Fußgänger".
Sobald ein Fußgänger zum Ersten mal erkannt wird, hält der Roboter an und speichert den Mittelpunkt des erkannten Kastens als Startposition.
Jetzt wird ein threshold berrechnet welcher der Distanz entspricht, die der fußgänger zurücklegen muss um den Zebrastreifen zu überqueren.
Der Threshold ist der Abstand der Box zur Bildmitte in pixeln + 75 pixel (threshold = |Startposition-Bildbreite/2| + 75). 
Sobald der Roboter hält kann der Fußgänger überqueren, und seine Position wird getracked. Ist die  Differenz zwischen der Startposition und der aktuellen Position des Fußgängers größer als der threshold, fährt der Roboter los und übergibt zurück an die State Machine.
Alternativ fährt der wieder Roboter los, wenn der Fußgänger nicht mehr im Bild ist.

