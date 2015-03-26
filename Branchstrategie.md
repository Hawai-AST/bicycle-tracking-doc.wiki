# Guidelines für die Arbeit mit Branches
Über den kompletten Zeitraum sollten zwei Branches die ganze Zeit verfügbar sein:
- stable
- master

Master ist hierbei nun der aktuelle Status der Applikation, welcher nur vollständig implementierte Features, User Stories bzw. Use Cases beinhaltet. Sobald die Applikation ein bestimmtes Qualitätsniveau für die aktuell fertiggestellten Features erreicht hat, wird der Stand auf die Stable branch gemerged und somit aktualisiert. Man sollte also jederzeit eine komplett funktionierende Version in der Stable-Branch vorfinden. Bei der Master-Branch sollte dies auch weitest möglich der Fall sein, es ist jedoch nicht garantiert (ggf. auftretend durch fehlerhaftes Mergen, fehlerhafte Änderungen des Build's, etc.). 

## Merge Rechte
### Master
Jeder darf nach der erfolgreichen Bearbeitung eines Issues in den Master mergen.

### Stable
In den Stable Branch darf nur der Architekt nach vorheriger Prüfung des Codes mergen.

## User Stories & Use Cases
Sowohl einzelne User Stories, als auch Use Cases bekommen ihre eigene Branch, so lange sie nicht den Status der Fertigstellung erreicht haben. Für die Namenskonventionen siehe [User Stories und Use Cases](Verlinkung-User-Stories-und-Use-Cases).