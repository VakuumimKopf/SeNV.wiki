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

#### Parken

#### Kreuzung

#### Fußgängerüberweg