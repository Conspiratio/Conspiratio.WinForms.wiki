Hier eine Übersicht über meine Änderungen im Branch für das Söldner & Räuber System:

Ergänzungen:
- Neues Räuber & Söldner System in einer ersten Version hinzugefügt
  - Neue Militärkarte (Schwerter im Kontor) mit Übersicht über alle Zollburgen und Räuberlager
  - Neues Verwaltungsfenster zur Verwaltung einer Zollburg oder eines Räuberlagers
  - Neuer Ereignisbildschirm bei Rundenende für militärische Ereignisse, hier werden auch die Kämpfe angezeigt
  - Neue Zeile in der Abrechnung für Sold (Bezahlung der Truppen in einer Zollburg oder einem Räuberlager)
- Einbau von Tooltips für Religions Icons im Bildschirm für neuen Spieler

Änderungen:
- Taler sind nun überall einheitlich mit Tausendertrennzeichen zur besseren Lesbarkeit formatiert
- Wenn das Spiel auf einen Rechtsklick wartet, so ist dies nun durch einen anderen Mauszeiger (Wappen) erkennbar
- Toleranz von 4 Einheiten einer Ware bei mangelndem Lagerraum eingebaut, d.h. es werden immer mind. 5 Einheiten gespendet aber nicht weniger. Für 4 Einheiten findet sich immer irgendwo Platz ...
- Balancing Lagerraum: Lagerraumpreis verdoppelt und Startlagerraum von 20 auf 30 erhöht

Korrekturen:
- Korrektur des Klickbereichs der Handelskarte für den Bildschirm "Handel", er ist nun etwas größer und deckt die gesamte Karte an der Wand im Kontor ab
- Unbeabsichtigtes Schließen des Spiels bei Rechtsklick auf Buttons z.B. in der Stadtansicht verhindert
- Die zufällige Auswahl eines Rohstoffs beim Hinzufügen eines Spielers zu einem Spiel konnte dazu führen, dass die Ermittlung des verfügbaren Lagerraums fehlerhaft war und die gesamte Ware gespendet wurde. Dies ist nun behoben
- Die Talerbeträge von finanziellen Zufallsereignissen sind nun im Falle eines Gesamtvermögens des Spielers von 0 oder weniger (Schulden) nicht mehr 0
 sondern entsprechend einem Betrag relativ zum Startkapital des Spielers
- Verschiedene Tippfehler und Groß-/Kleinschreibung korrigiert