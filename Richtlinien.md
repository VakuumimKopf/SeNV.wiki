## Arbeiten mit GitHub


### Issues

Bevor mit der Arbeit an einem Problem oder einer neuen Funktion begonnen wird, erstellt man ein entsprechendes Issue (sofern noch keins existiert). Dieses Issue benötigt einen passenden, prägnanten Namen und eine aussagekräftige Beschreibung, die das Ziel der Codeänderung klar umreißt. Abschließend werden die zuständigen Mitarbeiter dem Issue hinzugefügt. Handelt es sich um eine Unteraufgabe eines bereits bestehenden Issues, muss es als Sub-Issue erstellt werden.

### Branches

Nachdem ein passendes Issue erstellt wurde, wird eine neue Branch von der `main`-Branch abgeleitet, die speziell für dieses Issue vorgesehen ist. Diese Branch sollte idealerweise nach dem zugehörigen Issue benannt werden, um die Zuordnung zu erleichtern. Es ist wichtig darauf zu achten, nicht an Branches zu arbeiten, die anderen Mitarbeitern zugewiesen wurden.

### Pull Requests

Sobald die Bearbeitung eines Issues abgeschlossen ist, erstellt man mit der entsprechenden Branch einen Pull Request in Richtung der `main`-Branch. Dabei sollte das zu schließende Issue verlinkt werden, damit es automatisch geschlossen wird, oder es muss manuell geschlossen werden. Der Pull Request wird dann zeitnah von Oliver bearbeitet (eine kurze Nachricht kann hier oft hilfreich sein 😉). Direkte Push-Befehle auf die `main`-Branch werden grundsätzlich abgelehnt.


## Coding Style Guide

### Coding Style Tool
Wir nutzen für unser Projekt das Falke8 Tool, um unseren Code zu vereinheitlichen und zu Übersichtlichkeit zu gewährleisten. Dieses Tool sollte jeder auf seiner eigenen Arbeitsumgebung einrichten um sich an die vorgegebenen Richtlinien zu halten. Die Richtlinien zum Coding Style werden durch eine GitHub Action enforced, die den Code überprüft. 

### Kommentare

Kommentare sollten stets in englischer Sprache verfasst sein und dazu dienen, den aktuellen Codeabschnitt zu erläutern. Kommentare, die lediglich auskommentierten Code darstellen, sind nach Abschluss des zugehörigen Issues zu entfernen. Kommentare beziehen sich immer auf den nachfolgenden Code und sollten daher nicht unterhalb der Codezeilen stehen, die sie erklären.

### Variablen

Variablen sollten ausschließlich mit englischen Begriffen benannt werden. Dabei ist stets Kleinschreibung zu verwenden und einzelne Wörter sind durch Unterstriche zu trennen. Variablennamen müssen zudem leicht zuzuordnen sein und jegliche Verwechslungsgefahr ausschließen. Darüber hinaus ist darauf zu achten, Variablen möglichst lokal und privat zu deklarieren (globale Variablen sind zu vermeiden).