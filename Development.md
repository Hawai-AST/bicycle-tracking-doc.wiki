# Repos herunterladen
Als erstes sollte man einen Order erstellen, wo die Repos des Projektes heruntergeladen werden sollen, in diesem Fall wird `/root/projects` dafür verwendet. Nun öffnet man die Command Line/Terminal (oder die GitShell) und wechselt in das Verzeichnis. Nun lädt man beide Repositories über `clone` herunter:
```
$> git clone https://github.com/Hawai-AST/bicycle-tracking-frontend
$> git clone https://github.com/Hawai-AST/bicycle-tracking-backend
```
Dadurch sollten zwei Order `bicycle-tracking-frontend` und `bicycle-tracking-backend` mit dem Repo Inhalten entstanden sein.

# Vorbereiten des Frontends für development
Man öffne ein Terminal/Command Line und wechsle in das Verzeichnis des Frontends, mit dem oben genutzten Pfad wäre das `/root/projects/bicycle-tracking-frontend`. Nun wird der mitgelieferte `activator` wie folgt ausgeführt:

Linux:
```
$> ./activator run
```
Es sollte sichergestellt werden, dass die Datei Execution-Berechtigung hat, sonst `sudo chmod +x activator` ausfürhren.

Unter Windows:
```
$> activator run
```
Dies könnte ziemlich viel zeit in Anspruch nehmen da einige Dependencies und die Runtime runtergeladen werden. Sobald folgendes in der Ausgabe zu sehen ist, ist der erste Durchlauf zu Ende und die Applikation läuft: ![](http://puu.sh/gRJoz/09e4f57940.png)
Man beende nun die Application mit `Ctrl-D` wie angezeigt. Als nächstes wird das Projekt für die IDE aufgesetzt, dazu wird folgendes in der Command Line/Terminal ausgeführt:

Linux:
```
$> ./activator eclipse
```
Windows
```
$> activator eclipse
```
Oder `idea` wenn man Intellij benutzt.

Jetzt muss man nurnoch das Projekt in die IDE importieren, siehe [eclipse](http://help.eclipse.org/juno/index.jsp?topic=%2Forg.eclipse.platform.doc.user%2Ftasks%2Ftasks-importproject.htm) bzw. [intellij idea](https://www.jetbrains.com/idea/help/opening-reopening-and-closing-projects.html#d1287604e18527).


Zum testen wird später auch immer `activator run` ausgeführt. Dies compilet jedes mal wenn eine Änderung gemacht würde und die Seite neu geladen wurde.

# Vorbereiten des Backends für development
Man öffne ein Terminal/Command Line und wechsle in das Verzeichnis des Backends, mit dem oben genutzten Pfad wäre das `/root/projects/bicycle-tracking-backend`. Zum builden wird Gradle verwendet, um dies zu starten wird also folgende ausgeführt:

Windows:
```
$> gradlew bootRun
```
Linux:
```
$> ./gradlew bootRun
```
Auch hier werden wieder die Dependencies und Runtime heruntergeladen und kann somit etwas Zeit in Anspruch nehmen. Ist folgendes in der Ausgabe zu sehen, ist alles richtig durchgelaufen: ![](http://puu.sh/gRKAU/9ebd118f4f.png) Gegebenenfalls nun mit `Ctrl-C` abbrechen.

Als nächstes wird das Projekt für die IDE aufgesetzt, dazu wird folgendes in der Command Line/Terminal ausgeführt:

Linux:
```
$> ./gradlew eclipse
```
Windows
```
$> gradlew eclipse
```
Oder `idea` wenn man Intellij benutzt. Nun muss das Projekt nurnoch in die IDE importiert werden, siehe oben für die Schritte.

Für Gradle gäbe es eine Einbindung sowohl für Eclipse als auch für IntelliJ.

Eclipse:    
Man öffne den Eclipse Marketplace (Help -> Eclipse Marketplace). Wenn man nun nach `gradle` sucht sollte man [diese](http://puu.sh/gRL5i/f6ece6d1f1.png) Ergebnisse vorfinden. Beide funktionieren, zweites ist kleiner und beinhaltet weniger extras. Man wähle nun `install` bei dem gewünschten. Danach ggf. die optionalen Packete abwehlen und mit `confirm` weiter gehen. Wenn man das zweite Packet am anfang ausgewählt hat, kann es passieren, dass ein Fehler auftritt, dieser kann jedoch ignorier werden, es wird alles einwandfrei funktionieren. Danach müssen noch die Lizenzen akzeptiert werden und Eclipse neu gestartet werden. Es sollte nun der Gradle Task view zu verfügung stehen. (Wird dieser nicht angezeigt, kann dies über `Window -> Show View -> Other... -> Gradle -> Gradle Tasks` passieren). Als letzten schritt muss das Projekt noch als Gradle-Projekt markiert werden, dazu Rechtsklick auf das Projekt -> Configure -> Convert as Gradle Projekt. Nun sollte es auch möglich sein im Gradle view das Projekt auszuwählen.

Intellij IDEA:
IDEA kommt in der Version 13 und 14 standardmäßig mit einer Gradle integration. Wenn diese noch nicht eingeschalten ist kann dies über `Settings -> Plugins -> Gradle` geschehen. Wenn nun das Projekt neu geöffnet wird, sollte Intellij einen Hinweis zum Einschalten von Gradle geben, man sollte dort auf `import gradle projekt` klicken um den nachfolgenden Dialog mit OK bestätigen. 

Bei beiden kann der Code über den Task `build` erstellt werden und die Applikation über `bootRun` gestartet werden.