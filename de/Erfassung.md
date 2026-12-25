# Training erfassen

Öffne das **Trainingstagebuch** im fertigen [Katalogplan](Trainingsplan-erstellen.md) oder in der [manuellen Arbeitsmappe](Arbeitsmappe.md). Jede Zeile steht für eine Einheit. Die vorausgefüllten Werte zeigen den Plan. Lass **Erledigt** bis zum Training frei.

## Eine Einheit erfassen

1. Prüfe Datum, Baustein und Plan. Passe **Tatsächliche Minuten** an und trage in jedes Satzfeld dein Ergebnis in der angegebenen Einheit ein. Für 20 Sekunden Haltedauer trägst du 20 ein.
2. Trage für ausgelassene Sätze **0** ein. Lass zusätzliche Plätze frei. Im Katalogplan sind ungenutzte Felder grau. In der manuellen Mappe orientierst du dich an der Satzzahl im Plan.
3. Prüfe die **Last** je Übung. 0 steht für Körpergewicht, eine positive Zahl für Zusatzgewicht und eine negative für Unterstützung. Ab Woche 9 sieht das Beispiel in A Barrendips mit 6 kg Gewichtsweste vor. Hast du ohne Weste trainiert, ändere die Last auf 0.
4. Trage bei einem Zirkel die absolvierten Runden ein. Im Beispiel sind bei T1 und T2 jeweils fünf Runden Cal-Intervals geplant.
5. Bewerte bei Bedarf die **Anstrengung** von 1 bis 5 und schreibe eine Notiz. Lass das Thema für die gesamte Einheit auf **Allgemein** oder wähle, falls angeboten, eine Übung, einen Zirkel oder eine Station. In der leeren Vorlage kannst du das Thema selbst eintragen.
6. Wähle **Erledigt → Ja** oder trage `x` ein. Berechne die Mappe neu, speichere und schließe sie. Synchronisiere Sports. Termine und Uhraufzeichnungen bestätigen keine Tagebucheinträge.

## Ergebnis ansehen

Unter **Berechnungen** siehst du Soll und Ist je Übung. Fehlt ein Satzwert, kann das Ergebnis leer bleiben. Probiere den [Rechentest](Arbeitsmappe.md#das-beispiel-in-zwei-minuten-prüfen) aus.

Öffne in Obsidian die Tagesnotiz für Sätze und Notizen. Unter **Auswertung → Überblick** findest du [Trainingstrends](Sports-verwenden.md#trainingsdiagramme). Prüfe im Blatt **Rückblick** die Wochenminuten, beantworte die vier Fragen und markiere **Reflektiert**. Du kannst auch in der Wochennotiz schreiben. Bei einer bearbeitbaren Nextcloud-Freigabe synchronisiert Sports Antworten und Häkchen in beide Richtungen.

Zum [Planabschluss](Sports-verwenden.md#plan-abschließen-oder-wiederherstellen) siehst du alle Wochenrückblicke zusammen und schreibst den Planrückblick.

## Andere Trainingstagebuch-Layouts

Die aktuellen Downloads verwenden in leerer Vorlage und Beispiel die
Übungsgruppen A–E. Ältere Vorlagen können nur A/B/C enthalten.
Gruppennamen, Cal-Intervals und fünf Satzspalten sind Beispiele, keine vorgeschriebenen Übungsnamen
oder Grenzen. Das Plugin liest das Blatt, das unter **Erfassungsblatt** gewählt ist.
Behalte beim Ausfüllen das mitgelieferte Layout bei. Beim Umbau bewahrst du Session-IDs
und erfassten Verlauf und passt abhängige Formeln, Tabellen und Gültigkeitsregeln an.

### Eine Zeile pro Einheit anpassen

Benenne Übungsgruppen um, füge welche hinzu oder entferne sie, oder erweitere die Satzspalten. Eine gruppierte
Überschrift kann `Squat`, `D`, `Intervals` oder jeder andere Name sein, über **Erledigt** und
**1, 2, 3, …** (oder **Runden**). Strukturelle Spalten behalten ihre Namen.
Fasse keine zwei Übungsgruppen unter demselben Namen zusammen.

Flache Entsprechungen sind `Squat erledigt`, `Squat 1 Ergebnis`, `Squat 2 Ergebnis` usw.
`Circuit erledigt` mit `Circuit Runden Ergebnis` funktioniert ebenfalls. Nummerierte Eingaben und Runden
zählen nur mit der zugehörigen Erledigt-Markierung.

Für ein flaches Layout sind die Überschriften `Datum`, `Baustein` und `Plan` erforderlich.
Optional sind `Titel`, `Geplante Minuten`, `Tatsächliche Minuten`, `Status`,
`Notizen`, `Einheit-ID` und `Sportart`. Eigene Messspalten enden
auf ` Ergebnis`; Erledigt-Spalten enden auf ` erledigt` und enthalten WAHR, FALSCH oder
nichts. Verwende `Reps Ergebnis` statt einer beliebigen Überschrift `Reps`. Gruppierte Überschriften
sind die Ausnahme: Ihre Unterspalten werden als `<Gruppe> 1 Ergebnis` usw. importiert.

Für Zahlenvergleiche nennst du den Gruppennamen in Plan, eine Vorgabe pro Zeile:

```text
Squat) Kniebeuge: 6 x 5
Carry) Farmer's Walk: 4 x 30 m
Hold) Wandhalten: 3 x 20 s
Circuit: 4 Runden
```

Gruppennamen, Übungsnamen, Einheiten und Satzzahlen sind frei wählbar. Für Zeiten erkennt Sports `s`, `Sek.`, `Sekunden`, `min` und `Minuten`,
für Runden `Runden` oder `Runden`. Zusammengesetzte Anweisungen bleiben als Text lesbar. Für wechselnde
Zielwerte je Satz oder mehrere Messgrößen ist das zeilenbasierte Format besser, statt sie in Fließtext zu kodieren.

### Eine Zeile pro Satz oder Messwert

Wähle dieses Format für wechselnde Zielwerte je Satz oder mehrere Messgrößen pro Satz.

Verwende genau diese Überschriften. Weitere Sätze und Übungen ergeben neue Zeilen, keine neuen Spalten.

| Datum | Einheit-ID | Übung | Satz | Einheit | Soll | Ergebnis | Erledigt |
| --- | --- | --- | --- | --- | --- | --- | --- |
| JJJJ-MM-TT | kraft-1 | Kniebeuge | 1 | Wdh. | 8 | 8 | WAHR |
| JJJJ-MM-TT | kraft-1 | Kniebeuge | 1 | kg | 60 | 55 | WAHR |
| JJJJ-MM-TT | kraft-1 | Kniebeuge | 2 | Wdh. | 6 | | FALSCH |
| JJJJ-MM-TT | kraft-1 | Kniebeuge | 2 | kg | 65 | | FALSCH |
| JJJJ-MM-TT | kraft-1 | Farmer's Walk | 1 | m | 30 | 25 | WAHR |
| JJJJ-MM-TT | kraft-1 | Wandhalten | 1 | Sekunden | 00:30 | 00:25 | WAHR |
| JJJJ-MM-TT | intervalle-1 | Laufen Belastung | 1 | Sekunden | 60 | | FALSCH |
| JJJJ-MM-TT | intervalle-1 | Laufen Erholung | 1 | Sekunden | 90 | | FALSCH |

Diese Zeilen sind Beispiele, keine importierten Trainingsleistungen.

- Erforderliche Überschriften: **Datum, Übung, Satz, Einheit, Soll, Ergebnis**. Eine optionale
  **Einheit-ID** unterscheidet Einheiten am selben Tag; halte die IDs stabil.
  Ohne sie ergibt sich die Einheit aus Datum + Baustein, wiederhole Baustein also in jeder Zeile
  der Einheit (oder lass ihn überall leer).
- **Übung** ist ein beliebiger Name. **Satz** ist eine beliebige positive ganze Zahl, nicht auf
  1–5 begrenzt. Zeilen werden nach Satznummer sortiert; Lücken behalten ihre Bezeichnung.
- **Einheit** wird ausdrücklich angegeben und ist frei wählbar: Wdh., Wdh./Bein, Sekunden, Minuten, m, km,
  kg, Runden, RPE, % oder eine andere Messgröße. Zeitangaben erkennt Sports auch als `Sekunden` oder `Minuten`.
  Mehrere Zeilen mit gleicher Übung und gleichem Satz können verschiedene Messgrößen erfassen, etwa Wiederholungen und Last.
  Übung + Einheit + Satz müssen innerhalb einer Einheit eindeutig sein. Jede Einheit bleibt in Tabellen und Diagrammen getrennt.
- Die optionale Spalte **Zusammenfassung** steuert das Diagramm je Übung und Einheit: `Summe` (Standard),
  `Mittelwert`, `Minimum`, `Maximum` oder `Letzter Wert`. Setze sie in allen Zeilen dieser Übung und Einheit gleich.
  Nutze zum Beispiel `Mittelwert` für kg oder RPE, `Maximum` für Höchstlast
  und `Summe` für Umfang oder Zeit. Einzelne Satzwerte bleiben immer sichtbar.
- **Soll** und **Ergebnis** sind unabhängige nichtnegative Zahlen oder leer. Zielwerte
  können sich mit jedem Satz ändern. Ein leeres Soll bedeutet kein Zahlenziel, ein leeres Ergebnis
  nicht erfasst. Null ist ein echter Wert. Textanweisungen gehören in **Plan** oder **Notizen**.
- Zeiteinheiten akzeptieren Zahlen, native Excel-Zeiten, `mm:ss` oder `hh:mm:ss`. Zahlen
  in Minuten werden in Sekunden umgerechnet; Angaben mit Doppelpunkt bedeuten immer eine Dauer, unabhängig von
  der gewählten Zeiteinheit. Andere Einheiten bleiben genau wie benannt (keine Umrechnung von km in m).
- Mit einer Spalte **Erledigt** zählt nur WAHR als Ergebnis. FALSCH und leer sind verschiedene
  unerfasste Zustände. Ohne diese Spalte ist ein nicht leeres Ergebnis ein ausdrückliches Ergebnis.
  Zielwerte allein werden nie zu Leistungen.
- Optionale Felder der Einheit: **Baustein, Titel, Sportart, Plan, Status,
  Geplante Minuten, Tatsächliche Minuten, Notizen** und eigene Spalten, die auf ` Ergebnis` enden.
  Setze Baustein in der ersten Zeile einer verknüpften Einheit. Andere gemeinsame
  Angaben dürfen einmal stehen oder sich gleichlautend wiederholen. Widersprüchliche Werte werden abgelehnt;
  Notizen aus verschiedenen Zeilen bleiben erhalten. Datum ist in jeder Zeile Pflicht.
- **Plan** ist freier Text. Strukturierte Zielwerte und Ergebnisse speisen die Diagramme, ohne
  Anweisungen auszuwerten. Nutze ihn für Supersätze, Tempo, Pausen, AMRAP/EMOM-Anweisungen,
  Technikhinweise oder die Beschreibung eines Trainingsablaufs.
- Der Status einer Einheit ist unabhängig vom Erledigt-Stand der Sätze. Setze `Abgeschlossen` ausdrücklich,
  wenn es passt. Ohne Status bedeuten erfasste Ergebnisse `Begonnen`.
- Zielmesswerte führst du in eigenen Spalten auf ` Ergebnis` mit genau den Namen,
  die die Zielzuordnung in Strategie verwendet. Sie sind unabhängig von den Satzmessgrößen.

In diesem Format gibt es keine feste Zahl an Übungen, keine Pflicht zu Cal-Intervals und keine Grenze von fünf Sätzen.
Es unterstützt Zahlenmesswerte für verschiedenste Trainingsformen; das Plugin
leitet keine Beziehungen zwischen Übungen ab und bewertet keine Trainingsform automatisch.

## Dauer und Last

Verwende alltagstaugliche Einheiten: Ein 20-minütiger Lauf hat die Einheit `Minuten` und den Wert pro Satz
`20`, nicht `Sekunden` und `1200`. Kurze Halteübungen können in Sekunden bleiben. Halte Zielwert und
Ergebnis in derselben Einheit. `Handstand-Gehen: 3 x 3 m` verwendet zum Beispiel drei Satzfelder
in Metern, auch mit Dezimalwerten. Sports zeigt sie als Meter an.
Das ausgefüllte Beispiel gewichtet die geplante Intensität nach Sätzen,
ohne Zeit in Wiederholungen umzurechnen. Eine Laufaktivität,
die nur in Wochenplan steht, verwendet ihr Feld Minuten und braucht keine Zeile in Berechnungen.

Bei manueller gruppierter Erfassung liefert `A) Lockerer Lauf: 1 x 20 Minuten` ein Ziel in Minuten;
ein reines Zahlenergebnis `22` bedeutet 22 Minuten. Auch die Uhrzeitform `22:00` bedeutet 22
Minuten. Bei Vorgaben in Sekunden sind Zahlenergebnisse Sekunden. Obsidian
vereinheitlicht Zeiten intern und zeigt minutenbasierte Messwerte in Minuten;
kurze Halteübungen in Sekunden behalten ihre Einheit.

Optionale Gewichte je Abschnitt und die Formeln des Beispiels findest du unter
[Übungsgewichte](Arbeitsmappe.md#übungsgewichte).
