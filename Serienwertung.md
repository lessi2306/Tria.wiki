Bei einer Serienveranstaltung können nach Eingabe der Wettkampfdaten die verschiedenen Optionen für die Serienwertung in diesem Dialog individuell pro Wettkampf und unabhängig für Teilnehmer- und Mannschaftswertung definiert werden.

Bei der Teilnehmer-Serienwertung werden Staffel- und Teamwettkämpfe grundsätzlich nicht berücksichtigt und Stundenrennen nur bei einer Serienwertung nach Punkten.
Bei der Mannschafts-Serienwertung durch Zeitaddition werden Veranstaltungsorte nur berücksichtigt, wenn dort auch die Mannschafts-Tageswertung durch Zeitaddition erfolgt. Sonst werden grundsätzlich alle Orte berücksichtigt, wenn dort eine Mannschaftswertung definiert wurde.

![](https://github.com/lessi2306/Tria/blob/master/wiki-img/serwrtg.gif)

Für Serienveranstaltungen müssen nicht alle Tagesergebnisse bei der Serienwertung berücksichtigt werden. Im Bereich **"Wertung"** kann eine beliebige Anzahl von **Streichergebnissen** definiert werden (die aber naturgemäß kleiner als die Zahl der Veranstaltungsorte sein muss). Es werden dann grundsätzlich die schlechtesten Tagesergebnisse bei der Serienwertung nicht berücksichtigt.

Zusätzlich kann die Anzahl **Mindestwettkämpfe** festgelegt werden. Teilnehmer oder Mannschaften die diese Anzahl an Tageswertungen nicht erreichen, werden bei der Serienwertung nicht berücksichtigt.

In der Regel werden die Altersklassen den Teilnehmern in Abhängigkeit vom **Kalenderjahr des Wettkampfes** zugeordnet. Wenn jedoch bei einer Serienveranstaltung die Wettkämpfe nicht alle im gleichen Kalenderjahr stattfinden, muss hier das Jahr für die Definition der Altersklassen festgelegt werden. Damit ist sichergestellt, dass die Teilnehmer in allen Veranstaltungsorten in der gleichen Altersklasse gewertet werden. Dies ist Voraussetzung für eine Serienwertung.

Es können 1, 2 oder 1 von 2 Orten als **Pflichtwettkampf** definiert werden. Diese Wettkämpfe müssen erfolgreich beendet werden um in die Wertung zu gelangen und werden auch nicht als Streichergebnis berücksichtigt.

Wenn die Berechnung für verschiedene Teilnehmer oder Mannschaften in einer **identischen Platzierung** resultiert, kann die Wertung in einem der Austragungsorte als maßgeblich für das Gesamtergebnis definiert werden. Ansonsten wird bei Summengleichheit auch die gleiche Platzziffer vergeben.

Im Bereich **"Berechnungsoptionen"** kann zwischen eine Wertung durch Zeitaddition und verschiedene Wertungen durch Punktaddition gewählt werden. Die Wertungen nach Punkten unterscheiden sich durch unterschiedliche Zuordnungen von Wertungspunkten zur Platzierung.

Wenn die Punkte der Platzierung entsprechen, erhalten nicht platzierte Teilnehmer / Mannschaften einen Punkt mehr als der Letztplatzierte und in der Regel also für jeden Austragungsort eine unterschiedliche Punktzahl (abhängig von der Teilnehmerzahl). Durch Setzen der entsprechenden Option, kann stattdessen für alle Austragungsorte die gleiche und zwar höchste Punktzahl vergeben werden.

Bei der zweiten Möglichkeit erhalten die Erstplatzierten in der Regel je nach Austragungsort unterschiedliche Punkte. Auch in diesem Fall kann alternativ der Höchstwert als einheitlicher Punktzahl für die Erstplatzierten festgelegt werden. Nicht gewertete Teilnehmer erhalten hier grundsätzlich keine Punkte.

Der Screenshot zeigt die dritte Möglichkeit, bei der die Punkte den Platzierungen flexibel zugeordnet werden können.
In dem gezeigten Beispiel wird nur einen Platzierungsbereich verwendet, es können jedoch beliebig viele Bereiche mit unterschiedlichen Punktwerten definiert werden.

Die Liste der Wertungspunktbereiche beginnt grundsätzlich bei Platz 1. Die nachfolgenden Platzierungen müssen lückenlos und in aufsteigender Reihenfolge definiert werden. Sowohl für Platzierungen als auch für Punkte sind Werte von 1 bis höchstens 9.999 zulässig. Platzierungen außerhalb der definierten Bereiche werden wie nicht gewertete Teilnehmer/Mannschaften behandelt.
Die Wertungspunkte werden pro Bereich mit einem Anfangswert und einem konstanten Punkteabstand zur nächsten Platzierung entweder aufsteigend (Inkrement) oder absteigend (Dekrement) definiert. Die Auswahl von Inkrement oder Dekrement steht nur für den ersten Bereich zur Verfügung und gilt für die gesamte Liste.

Für alle Teilnehmer und Mannschaften werden pro Austragungsort Punkte entsprechend ihrer Tagesplatzierung und der hier definierten Zuordnung berechnet. Die Summe der Punkte über alle Orte bestimmt das Endergebnis.
Bei aufsteigenden Punktwerten (Inkrement) wird die kleinste Punktzahl als Sieger gewertet, bei absteigenden Punktwerten (Dekrement) die höchste Punktzahl.

Nichtgewertete Teilnehmer/Mannschaften oder mit einer Platzierung außerhalb des definierten Bereiches erhalten bei absteigenden Punktwerten 0 Punkte, bei aufsteigenden Punktwerten den höchst definierten Punktzahl + 1.

Bei Zeitaddition wird grundsätzlich die niedrigste Summe der Endzeiten über alle bei der Wertung berücksichtigte Orte als Sieger gewertet.