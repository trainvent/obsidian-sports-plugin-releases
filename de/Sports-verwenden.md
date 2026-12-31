# Sports verwenden

Starte mit **Dashboard öffnen** oder füge deiner eigenen Startseite einen `sports-dashboard`-Block hinzu. Plane in den Wochennotizen, trage Ergebnisse
in die Arbeitsmappe ein und schreibe eigene Kommentare außerhalb der erstellten Abschnitte.

Das Dashboard zeigt Montag bis Sonntag. Mit den Pfeilen wechselst du wochenweise,
**Heute** springt zurück zu heute, und ein Tag in der Leiste zeigt seine Einheiten.
**Diese Woche**, **Auswertung**, **Protokoll** und **Pläne**
öffnen die Wochennotiz, die Trends, das Trainingsprotokoll und die Pläne. Das Zahnrad öffnet die Sports-Einstellungen.
Abschließen, Wiederherstellen und die Anleitungen erreichst du über die Befehlspalette.

Arbeitsmappe, Kalender und Uhr funktionieren unabhängig voneinander. Du kannst eine Quelle allein oder mehrere gemeinsam nutzen:

- Die Arbeitsmappe liefert Trainingsplan und manuell eingetragene Ergebnisse.
- Der Kalender liefert geplante Aktivitäten und die Wochenplanung.
- Die Uhr liefert aufgezeichnete Aktivitäten und deren verfügbare Messwerte.

Navigation und neu erstellte Notizen richten sich nach den vorhandenen Daten. Kalenderpläne allein erzeugen keine Messwertdiagramme; fehlende Tempo-, Puls- oder Kraftwerte erzeugen keine leeren Diagrammabschnitte. Bestehende Notizen und eigene Texte bleiben erhalten. Ohne Quelle führt dich das Dashboard zu den Einstellungen.

## Einstellungen

**Quellen** enthält **Arbeitsmappe**, **Zeitplan**, **Armbanduhr** und **Synchronisieren**. Unter Armbanduhr wählst du zuerst
dein **Gerät**; danach erscheinen nur dessen Einstellungen. Mehrere Geräte können gleichzeitig aktiv sein. Öffne **Arbeitsmappe → Einrichtung → Katalog öffnen** für die geführte Planung.
Wenn du die Tabelle selbst aufbauen möchtest, klappe **Manuell erstellen** auf. Dort findest du die Arbeitsmappen-Anleitung, die leere Vorlage und das Beispiel. Unter **Blätter** legst du die Blattnamen fest.
**Anzeige** steuert Notizordner, Diagramme und Dashboard. **Erweitert → Standardwerte setzen** stellt Synchronisierungs- und Anzeigeeinstellungen wieder her, wählt bei vorhandenem Plan **Trainingsplan** als Zeitraum und setzt den Verlauf von Garmin und Google Health auf vor 90 Tagen. Die Downloadsprache folgt danach wieder Obsidian; Eigenschaften geöffneter Sports-Notizen klappen ein. Notizordner, Quellen, Trainingsdaten und eigene Texte bleiben erhalten. **Erweitert** enthält außerdem die Wiederherstellungswerkzeuge.

**Arbeitsmappe verbinden** öffnet direkt diese Einstellungen, klappt **Arbeitsmappe** auf und fokussiert das Cloud-Link-Feld. Eine zusätzliche Einrichtungsbox gibt es nicht.

Sports übernimmt anfangs die Obsidian-Sprache und speichert seine Sprache pro Vault. Ein Sprachwechsel in Obsidian benennt Notizen nicht automatisch um. **An … anpassen** unter **Quellen** übernimmt die neue Sprache ausdrücklich. Synchronisieren beendet unvollständige Verschiebungen zur gespeicherten Sprache und entfernt nur leere alte Ordner; eigene Speicherorte und persönliche Texte bleiben erhalten.

Unter **Erweitert → Sprache der Arbeitsmappe** folgt **Wie Obsidian** der aktuellen Sprache von Obsidian. Du kannst auch Deutsch oder Englisch festlegen. Diese Auswahl gilt für den Katalog, beide Markdown-Downloads, Vorlagen und Beispiele. **Anleitung öffnen** verwendet die Sprache von Sports.

## In dieser Anleitung

- [Deine Notizen](#deine-notizen)
- [Eigenschaften und Tags](#eigenschaften-und-tags)
- [Trainingsdiagramme](#trainingsdiagramme)
- [Zeitpläne und Kalender](#zeitpläne-und-kalender)
- [Garmin-Aktivitäten synchronisieren](#garmin-aktivitäten-synchronisieren)
- [Google-Health-Aktivitäten synchronisieren](#google-health-aktivitäten-synchronisieren)
- [Trainingsdateien (Apple Watch und andere Uhren)](#trainingsdateien-apple-watch-und-andere-uhren)
- [Plan abschließen oder wiederherstellen](#plan-abschließen-oder-wiederherstellen)

## Deine Notizen

Nutze die Einbettung auf deiner Startseite oder das Dashboard für aktuelle Fortschritte und anstehendes Training, das Protokoll für vergangene Trainingstage und die Auswertung für Trends. Die vier Auswertungsnotizen teilen sich Navigation und Zeitraumwahl. Standardmäßig verwendet **Trainingsplan** das Startdatum aus Strategie bis heute, einschließlich der Uhrenaktivitäten in diesem Zeitraum. Ohne datierten Plan gilt **Letzte 30 Tage**. Ein selbst gewählter anderer Zeitraum bleibt bis zur nächsten Änderung oder zum Zurücksetzen erhalten. Synchronisiere die Arbeitsmappe nach einer Änderung des Startdatums. Pläne und Strategie liegen unter Struktur.

Trainingskacheln aus der Arbeitsmappe zeigen Trainingsblock und Status in einer kompakten Zeile. Öffne **Übungen**, **Ergebnisse** oder **Context**; dabei schließen sich die anderen Bereiche. Ergebnisse enthält weiterhin das Plan-/Ergebnisdiagramm, Context die verknüpften Routinen und Einheitsnotizen. Das Dashboard und beide Startseiten-Widgets verwenden dieselbe Darstellung.

Der Standard-Notizordner ist `Sports/`. Dateien entstehen, sobald ihre Quelldaten vorliegen. Ordner- und Notiznamen folgen der gespeicherten Sports-Sprache. Ein Wechsel der Obsidian-Sprache allein verschiebt keine Notizen. Wähle unter **Quellen** ausdrücklich **An … anpassen**, um Sports umzustellen. Selbst verschobene Notizen bleiben an ihrem Ort.

Nachdem du über eine Woche nachgedacht hast, hake **reviewed** in den Eigenschaften der Wochennotiz an. Der Sonntagsknopf im Dashboard und im vollständigen Widget wechselt dann zu **✓ Woche reflektiert**. Entferne den Haken, um die Erinnerung zurückzuholen. Die Synchronisierung behält deine Wahl bei.

| Pfad | Inhalt |
| --- | --- |
| `Struktur/Sports.base` | Wochen, Routinen, Tage und Wochenrückblicke |
| `Auswertung/Heatmap.md` | Kalender und gestapelte Tagessäulen mit Details zum gewählten Tag |
| `Auswertung/Überblick.md` | Gemeinsamer Wochenumfang und Sportanteile |
| `Journal/Wochen/JJJJ-MM-TT.md` | Wichtigste Notiz für Wochenplanung, Ergebnisse und Rückblick |
| `Struktur/Pläne.md` | Ziele, wöchentliche Steigerung und anstehende Einheiten |
| `Struktur/Strategie.md` | Programmaufbau und wiederkehrender Zeitplan |
| `Protokoll.md` | Trainingseinträge: Wähle das Datum für die Tagesnotiz oder den Trainingsnamen für die Routine |
| `Journal/Tage/JJJJ-MM-TT.md` | Details der Einheiten, Sätze, Aufzeichnungen und eigene Reflexion |
| `Auswertung/Kraft.md` | Fortschritt nach Bewegungsmuster und bei Isolationsübungen nach Muskelgruppe; Kraftumfang und Vorgabenvergleich |
| `Auswertung/Ausdauer.md` | Erfasster Ausdauerumfang sowie Lauf- und Schwimmpace |
| `Ziele/<goal_id>.md` | Zielwerte, zugeordnete Ergebnisse, passende Aktivitäten und Rückblicke |
| `Routinen/` | Erklärungen, Übungen und Steigerungen je Routine; verlinkt aus Plänen und Protokoll |

Wochennotizen gibt es für die aktuelle Woche, für importierte Einheiten und für die Wochen im Blatt **Rückblick**.
Tagesnotizen unter Journal gibt es für heute und frühere Tage mit Einträgen aus Arbeitsmappe oder Uhr
sowie für aktivierte Kalendertermine. Öffnest du im Dashboard einen künftigen Tag, entsteht auch dessen geplante Tagesnotiz. Plane in Journal/Wochen; im Protokoll findest du die erfassten Tage.
Zielkategorien unterscheiden Entwicklung und Erhaltung; beide können Ergebnisse aus der Arbeitsmappe
und Uhr-Aktivitäten nutzen. Die Zuordnung der Quellen legst du in Strategie fest.

Das importierte Training verwaltet Sports. Schreibe eigene Beobachtungen in die Abschnitte für Reflexion oder Rückblick darunter. Erledigt-Status aus der Arbeitsmappe, Uhr-Aufzeichnungen und erreichte Ziele sind voneinander unabhängig.

Du kannst verwaltete Notizen innerhalb des Vaults umbenennen oder verschieben. Lösche eine optionale erstellte Notiz, damit sie nicht mehr aktualisiert wird; **Einstellungen → Sports → Erweitert → Fehlende Notizen neu erstellen** stellt gelöschte Seiten wieder her. Routinen erscheinen nur, wenn sie in deinem Plan oder im importierten Training vorkommen. Entfällt eine Routine, entfernt Sports ihre unveränderte Notiz gemäß deinen Obsidian-Löscheinstellungen. Notizen mit eigenen Ergänzungen bleiben unter `Archive/Previous routines/` erhalten. Ein Notizbezug auf eine Übung erzeugt keine zusätzliche Routine.

Die frühere Übersicht im Wurzelordner, der Kalender, der Routinen-Index und der separate Tagesindex werden nicht mehr erstellt. Die aktuelle Übersichtsseite ist `Auswertung/Überblick.md`. Eine unveränderte Übersicht ohne eigenen Text wird entfernt; angepasste Kopien werden archiviert. Andere vorhandene Kopien bleiben in `Archive/Previous pages/` erhalten, einschließlich deines Textes. Strategie und die ausführlichen Diagrammseiten bleiben verfügbar.

## Eigenschaften und Tags

Beim Öffnen einer Sports-Notiz klappt Sports die Eigenschaften ein. Das gilt auch für wiederhergestellte Tabs. Wenn du die Eigenschaften aufklappst, bleiben sie offen, bis du die Notiz wechselst oder die Standardwerte zurücksetzt.

Das Dashboard und die Einbettung auf deiner Startseite dienen der Navigation. Überblick und Anleitungen verweisen über die Eigenschaft **related** auf zugehörige Notizen; die Pläne verlinken Routinen und datierte Einheiten. Links stehen dort, wo sie eine Beziehung beschreiben: Ziel-Links in den Eigenschaften
der Routinen, ein Link zur Wochennotiz an jedem Tag und datierte Links in Protokoll und Plänen.

| Notiz | Verwaltete Eigenschaften | Quelle |
| --- | --- | --- |
| `Auswertung/Überblick.md` | `related` (Links zu Kraft, Ausdauer und Heatmap) | Ausführliche Diagrammseiten |
| `Ziele/<goal_id>.md` | `goal_id`, `category`, `garmin_types` | Tabelle Goals und aufgelöste Quellenzuordnung |
| `Routinen/<Name>.md` | `targets` (Liste von Ziel-Links) | Beziehungen zwischen Teilen und Zielen; Lauf- und Schwimmziele |
| `Journal/Tage/JJJJ-MM-TT.md` | `date`, `week` (Link zur Wochennotiz) | Datum des Eintrags und seine Woche ab Montag |
| `Journal/Wochen/JJJJ-MM-TT.md` | `week_start`, `week_end`, `program_week`, `phase` | Kalenderdaten und zugehörige Planwoche |

Zielkategorien erscheinen als **Entwicklung** oder **Erhaltung**. Ausgangswert, Ziel und
Teststandard stehen im Text der Zielnotiz. Leere optionale Eigenschaften entfallen;
eine Woche außerhalb des Plans hat zum Beispiel weder program_week noch phase.

Die Eigenschaften einer Routine können so aussehen:

```yaml
---
targets:
  - "[[Sports/Ziele/muscle-up|Muscle-up]]"
  - "[[Sports/Ziele/pistol|Pistol Squat]]"
tags:
  - sports/planning
  - sports/goals
---
```

Sports verwendet in den Links deinen eingestellten Notizordner. Die Synchronisierung aktualisiert die verwalteten
Eigenschaften aus den importierten Daten. Zielzuordnungen und Plandaten änderst du in der
Arbeitsmappe; Änderungen an diesen Eigenschaften in Obsidian werden nicht zurückgeschrieben.
Andere eigene Eigenschaften bleiben erhalten. Eigenschaftsnamen und Tags bleiben in jeder Sprache gleich.

| Gemeinsamer Tag | Seiten |
| --- | --- |
| `sports/planning` | Pläne, Strategie, Routinen, Wochen |
| `sports/goals` | Pläne, Ziele, Routinen |
| `sports/training` | Protokoll, Tage, Wochen |
| `sports/analytics` | Überblick, Heatmap, Kraft, Ausdauer |
| `sports/guide` | Alle vier Anleitungen |
| `sports/running`, `sports/swimming` | Passende Routinen und Ziele mit diesen aufgelösten Garmin-Typen |

Nutze den Tag-Bereich von Obsidian oder suche nach einem Tag wie `tag:#sports/planning`, um
zusammengehörige Notizen zu finden. Sports aktualisiert diese Tag-Gruppen bei der Synchronisierung, entfernt veraltete verwaltete
Tags und behält deine eigenen. Für eigene Gruppen verwendest du eigene Tag-Namen.

### Wochen und Routinen durchsuchen

Beim ersten Planimport erstellt Sports `Struktur/Sports.base`, sofern noch keine Base vorhanden ist.
Bei einem Plan mit nummerierten Wochen öffnet sich die neue Base mit **Programmwochen**.
Dort siehst du die Wochen vom Planbeginn bis zum Planende mit geplanten und tatsächlichen Minuten.
**Programmtage** zeigt die vorhandenen Tagesnotizen dieser Wochen bis heute, die neueste zuerst.
Jeder Tag verlinkt seine Woche. Über **Alle Wochen** und **Alle Tage** erreichst du das gesamte Journal.
Ohne nummerierte Planwochen zeigen **Wochen** und **Tage** direkt das gesamte Journal.

**Routinen** verlinkt die Trainingsziele. **Wochenrückblicke** zeigt pro Planwoche das Häkchen **Reflektiert** und die vier
Antworten. Bearbeite sie in der Wochennotiz. Sports übernimmt sie in die Eigenschaften
und bettet diese Ansicht beim Planabschluss in die Zusammenfassung ein.
Vorhandene Bases behalten ihre eigenen Ansichten.
Um die neuen Ansichten auszuprobieren, benenne `Struktur/Sports.base` im selben
Ordner in `Sports-previous.base` um und synchronisiere deinen Plan. So kannst du
beide Versionen vergleichen. Prüfe anschließend, welche Links noch zur alten Base führen.

Aktiviere das Kern-Plugin **Bases**, um diese sortierbaren Tabellen zu nutzen. Nur Notizen
in deinem aktuellen Sports-Ordner werden berücksichtigt; Sicherungen und der Routinen-Index sind ausgeschlossen.

Die Base liest vorhandene Eigenschaften und braucht keine eigene Synchronisierung. Spalten,
Sortierung und Filter kannst du frei anpassen: Sports behält vorhandene Base-Ansichten und aktualisiert bei der Migration ihre Ordnerangaben. Änderungen an verwalteten Eigenschaften über
eine Base werden bei der Synchronisierung trotzdem ersetzt. Ändere diese Werte in der Arbeitsmappe.

### Training in eine andere Notiz einbetten

Das vollständige Widget zeigt heute, anstehende Einheiten und Links zu **Diese Woche**, **Überblick** und **Protokoll**:

````markdown
```sports-dashboard
```
````

Aktiviere **Einstellungen → Sports → Anzeige → Letztes Training anzeigen**, um die letzten Ergebnisse und die Zusammenfassung der letzten sieben Tage einzublenden.

Nur das heutige Training, ohne Navigation, letzte Ergebnisse oder anstehende Einheiten:

````markdown
```sports-today
```
````

Beide funktionieren in der Leseansicht und in Live Preview. Wähle ein Datum, um seine Tagesnotiz zu öffnen, auch wenn kein Training geplant oder aufgezeichnet ist.
Vorhandene `sports-today`-Blöcke zeigen jetzt nur noch heute; ändere sie zu `sports-dashboard`, um das vollständige Widget zu behalten.

## Trainingsdiagramme

Übungsvergleiche zeigen ausdrückliche Ziele und aufgezeichnete Ergebnisse, jede Einheit
getrennt. Tagesnotizen enthalten Satztabellen und Diagramme für Plan und Ergebnis: farbige Umrisse
zeigen Pläne, grüne Balken Ergebnisse. Jedes Diagramm unterstützt zwei Einheitentypen mit eigener linker und rechter Achse.
Wiederholungen und Runden teilen sich eine Zählachse; Zeit wird als min:ss angezeigt. Ein dritter Einheitentyp bekommt ein eigenes Diagramm.
Die Reihenfolge der Übungen bleibt in jedem Diagramm erhalten; Höhen verschiedener Einheiten sind nicht vergleichbar. Zeilenbasierte Erfassung verwendet die eingestellte Zusammenfassung
(standardmäßig die Summe); einzelne Satzwerte bleiben verfügbar. Teilsummen sind gekennzeichnet.

**Überblick** kombiniert erfasste Minuten aus Arbeitsmappe und nicht eindeutig
zugeordneten Uhr-Aufzeichnungen in Wochenbalken nach Sport und einem Anteilsring.
A/B/T/X zählen als Kraft und Technik. Eine Uhr-Aufzeichnung wird nur dann aus den
zusätzlichen Minuten entfernt, wenn je ein Eintrag mit positiver Dauer anhand von
Datum und erkannter Sportart eindeutig zusammenpasst. Mehrdeutige Zuordnungen
bleiben getrennt. Quellen und Anstrengungs-/HF-Vergleiche sind eingeklappt verfügbar.

**Heatmap** zeigt pro Tag eine Säule mit den gesamten Trainingsminuten. Die Sportart mit den meisten Minuten steht jeweils unten. Wähle einen Tag im Kalender oder im Diagramm, um seine Einheiten zu sehen. Leere Felder bedeuten, dass keine Minuten erfasst wurden.

**Kraft** gruppiert Übungen nach dem primären Bewegungsmuster aus der Übungsbibliothek.
Unter **Isolationsübungen** siehst du die Entwicklung je Hauptmuskel, etwa für den
Beinbeuger. Fehlt die Muskelangabe, erscheint die Übung unter ihrem Namen.
Bei älteren Plänen ohne Bewegungsmuster kann die Einteilung nach Zug, Drücken und Statisch erscheinen.

Sports vergleicht den besten Wert je Trainingstag in Wiederholungen, Sekunden oder Metern bei gleicher
Übungsvariante, Einheit und erfasstem Zusatzgewicht. Fehlendes Gewicht unterscheidet
sich von null. Der Median der letzten drei vergleichbaren Tage wird mit den drei
vorherigen verglichen; bei nur vier oder fünf Datenpunkten werden zwei mit zwei
verglichen. Die Toleranz von 5 % ist eine Darstellungsregel, keine wissenschaftlich
bestätigte Schwelle für körperlichen Kraftverlust. Widersprüchliche Übungstrends
bleiben Gemischt. Geänderte oder uneindeutige Gewichte, über 28 Tage alte Ergebnisse
und zu wenige Beobachtungen lassen den Schluss offen. Weniger vorgegebene
Wiederholungen bedeuten nicht automatisch Kraftverlust. Aufgeklappt zeigen die Karten
Werte, Anzahl der Tage, erfasstes Gewicht und den Link zur letzten Tagesnotiz.

Garmin-Cal-Intervals zählen auch mit dem importierten Typ HIIT/Cardio zum
Kraftumfang. Minuten und Herzfrequenz allein liefern keinen wiederholungsbasierten
Kraftfortschritt. Übungsschwierigkeiten werden nicht in erfundene Kraftwerte umgerechnet.

Der eingeklappte **Vergleich mit der Vorgabe** verwendet Arbeitsmappenwerte. Bei
100 % entspricht der bewertete Übungsumfang der Vorgabe; fehlende Ergebnisse werden
ausgelassen. Einheits- und Tageswerte sind Medianwerte, keine Prozente der
persönlichen Zielerreichung. Das skalierte Vergleichsdiagramm zeigt Leistung ×
geplante Intensität / 100; bei 100 % stimmen die Linien überein. Gefühlte Anstrengung
hat eine eigene Skala von 1–5, geplante Intensität von 0–10. Der rohe Vergleich nutzt
eine Achse von 0–200 %; höhere Werte bleiben in der Punktbeschriftung. Zielseiten
trennen Übungsmessungen nach ID, Einheit und Gewicht. Fehlende oder mehrdeutige
Übungszuordnungen werden ausgelassen.

**Ausdauer** zeigt passende erfasste Ausdauereinheiten sowie Lauf- und Schwimmpace
mit HF-Trends. Schnelleres Tempo liegt auf der Pace-Achse höher; HF-Zonen haben eine
eigene Achse. Linien verbinden vorhandene Messwerte. Uhr-Aufzeichnungen erledigen
keine manuellen Arbeitsmappeneinheiten. Berechnungsgrundlagen stehen unter
[Bewertung und Übungsbibliothek](Arbeitsmappe.md#bewertung-und-übungsbibliothek).

Diagramme werden lokal in der Leseansicht oder in Live Preview gezeichnet, solange Sports aktiviert ist.
Der Quellmodus zeigt lesbare Codeblöcke; ein externer Diagrammdienst wird nicht verwendet.

HF-Zonen verwenden aufgezeichnete Zonenzeiten, wenn vorhanden. Sonst schätzt
Sports die Zone aus der durchschnittlichen Herzfrequenz des Trainings anhand
der vier **HF-Zonengrenzen (bpm)** in Strategie. Das ist eine geschätzte Zone
des Durchschnitts, keine gemessene Zeitverteilung. Die geplante Intensität
erscheint als gestrichelte Linie mit zwei Zielmarken; kleinere Ergebnispunkte
liegen davor. Die gestrichelte Linie lässt den Platz zwischen den Marken frei.

## Zeitpläne und Kalender

Aktiviere **Zeitplan anzeigen**, um den gewählten Zeitplan im Dashboard und in den
Wochennotizen zu zeigen. Standardmäßig ist er aus; ein Wechsel der **Quelle des Zeitplans** schaltet ihn ein.
Wähle **Arbeitsmappe** oder **ICS-Kalender**. Die nicht gewählte Quelle wird
weder synchronisiert noch angezeigt. Wiederkehrende Einträge beschreiben Pläne, keine erledigten Einheiten.

### ICS-Kalender verbinden

Wähle in **Einstellungen → Sports → Quellen → Zeitplan** als Quelle **ICS-Kalender**, füge den ICS-Abonnementlink eines eigenen Trainingskalenders ein und wähle dann **Jetzt synchronisieren**. Bei Google Calendar verwendest du die geheime Adresse im iCal-Format. Bei Nextcloud fügst du den öffentlichen Freigabelink des Kalenders oder einen ICS-Abonnement- bzw. Exportlink ein. Öffentliche Freigabelinks werden automatisch in ICS-Exporte umgewandelt; private CalDAV-Adressen mit Anmeldung werden nicht unterstützt. HTTPS- und `webcal://`-Links funktionieren (`webcal` wird über HTTPS geladen).

Kalendertermine erscheinen im Dashboard, in eingebetteten Widgets und in den Wochennotizen. Die Aktualisierung folgt **Beim Start synchronisieren** und dem **Synchronisierungsintervall**. Nach einem erfolgreichen Download ersetzen Änderungen und Löschungen die zwischengespeicherten Termine; bei einem Fehler bleibt der bisherige Zwischenspeicher. ICS ist schreibgeschützt: Termine legst du in Google Calendar oder Nextcloud an, verschiebst und löschst sie dort. Workouts werden dadurch weder als erledigt markiert noch wird die Arbeitsmappe geändert.

Jede Aktualisierung importiert Termine mit Beginn in den letzten 30 Tagen bis zu den nächsten 365 Tagen, einschließlich Serien und Ausnahmen. Termine mit Uhrzeit verwenden die Zeitzone des Geräts; ganztägige Termine behalten ihr Kalenderdatum. Mehrtägige Termine erscheinen an ihrem ersten Tag. Spätere Termine kommen mit einer späteren Aktualisierung. Feeds sind auf 5 MB begrenzt, Serien auf 50.000 Vorkommen je Aktualisierung.

Der Abonnementlink und die importierten Termine werden lokal in den Plugin-Daten des Vaults gespeichert und können durch Vault-Synchronisierung oder Sicherungen kopiert werden. Behandle einen geheimen Abonnementlink wie ein Passwort. Anfragen gehen direkt an den eingestellten Kalenderanbieter; es werden keine Vault-Daten hochgeladen. Leere den Link und synchronisiere, um die Verbindung zu trennen und importierte Termine aus den erstellten Notizen zu entfernen. Für erstellte Notizen gilt der übliche Bearbeitungsschutz.

### Kalenderpläne und Uhr-Aufzeichnungen zuordnen

Wochen- und Tagesnotizen, Dashboard und eingebettete Widgets zeigen eine Uhr-Aktivität innerhalb ihrer geplanten Workout-Kachel, wenn die Sportart passt und sich die Aufzeichnung weitgehend mit der geplanten Zeit überschneidet. Eine Schwimmeinheit von 08:00–09:00 kann zum Beispiel eine Garmin-Aufzeichnung von 08:10–09:00 enthalten. Die Kachel hält geplante Minuten und aufgezeichnete Messwerte getrennt. Nicht zugeordnete Aktivitäten bekommen eigene Kacheln; gleich plausible Zuordnungen bleiben getrennt. Ganztägige Termine und Einträge ohne Dauer werden nicht automatisch zugeordnet.

Die Zuordnung funktioniert für ICS-Kalendertermine und für den Wochenplan der Arbeitsmappe. Verknüpfungen werden nach jeder Aktualisierung aus den aktuellen Quelldaten neu berechnet; Kalender, Garmin-Aufzeichnungen, manueller Erledigt-Status und Summen der Auswertung bleiben unverändert. Mehrere Aufzeichnungen können zu einem geplanten Termin gehören, eine Aufzeichnung erscheint aber nur einmal. Vorhandene Änderungen und Reflexionen behalten ihren üblichen Schutz.

### Kalendertermine mit Zielen verknüpfen

Füge der Beschreibung eines Termins eine Zeile hinzu, um ihn einem Ziel aus Strategie zuzuordnen:

```text
goal-id: swimming
```

Verwende die genaue `goal_id` aus Strategie, nicht den angezeigten Titel. Mehrere Ziele schreibst du als `goal-ids: swimming, running`. Der Termin erscheint dann auf der Seite des Ziels und in den Routinen, die über die Verknüpfung von Teilen und Zielen in Strategie oder über die Zuordnung von Garmin-Typen damit verbunden sind. Ein eigenes Ziel mit dem Garmin-Typ `swimming` speist zum Beispiel **Routinen/Schwimmen**. Diese Verknüpfungen helfen auch, Garmin-Aufzeichnungen zuzuordnen, wenn ein Termin einen allgemeinen Titel wie „Morgentraining“ trägt.

Genaue Ziel-IDs aus Strategie funktionieren in der Beschreibung auch ohne Bezeichnung: `swimming` oder `Verein swimming`. IDs müssen für sich stehen, getrennt durch Leerzeichen, Kommas oder Semikolons; Wortteile werden nicht erkannt. Ein ausdrückliches `goal-id:` hat Vorrang. Nur diese IDs ordnen Kalendertermine Zielen und Routinen zu. Termintitel und angezeigte Zieltitel können in jeder Sprache sein; Beschreibungen ohne bekannte ID bleiben unzugeordnet. Im Hauptkalender bleiben alle Termine sichtbar. Die Zeile mit der ID wird in Workout-Kacheln ausgeblendet. Auf Routinen- und Zielseiten teilen passende Aufzeichnungen die datierte Tabellenzeile des Termins. Wochen- und Tagesnotizen zeigen sie innerhalb der Terminkachel.

### Übungsverlauf auf Zielseiten

Unter **Strategie → Ziele → Übungsgruppen** legst du fest, welche Übungen im Verlauf erscheinen. Trage dafür die passenden Gruppen aus der Übungsbibliothek ein. So kannst du Handstand-Gehen für dein Handstandziel verfolgen, auch wenn zur selben Routine Klimmzüge gehören.

Der Verlauf zeigt zuerst die Leistung, etwa die Strecke in Metern. Zusatzgewicht und Unterstützung kannst du getrennt auswählen. Gewichtsreihen, die im gesamten Zeitraum nur Nullen enthalten, bleiben ausgeblendet.

### Kompakte Sportseiten

Routinen- und Zielseiten verwenden kompakte Tabellen. **Wiederkehrender Zeitplan** führt jede Kalenderserie einmal mit Wochentagen, Uhrzeit und Wiederholung auf. Die datierten Tabellen enthalten einmalige Termine, verschobene Vorkommen und aufgezeichnete Einheiten; eine verknüpfte Garmin-Aufzeichnung bleibt in der Zeile ihres geplanten Termins. Nicht aufgezeichnete Vorkommen einer Serie werden nicht als eigene Zeilen wiederholt. Wochen- und Tagesnotizen behalten ihre Workout-Kacheln.

## Garmin-Aktivitäten synchronisieren

Wähle am Desktop **Einstellungen → Sports → Quellen → Armbanduhr**, wähle **Garmin** als Gerät und dann **Garmin verbinden**. Melde dich mit
E-Mail-Adresse und Passwort deines Garmin-Kontos an und gib bei Bedarf den Bestätigungscode ein. Python,
Terminalbefehle oder eine separate Installation sind nicht nötig. Diese Verbindung ist experimentell,
bis Anmeldung, Zwei-Faktor-Bestätigung und Token-Erneuerung mit einem echten Konto geprüft sind.

Mit dem Verbinden erlaubst du ausdrücklich Netzwerkzugriffe auf Garmin und startest einen Aktivitätsimport.
Passwörter und Bestätigungscodes existieren nur im Anmeldedialog und werden nie
gespeichert. Sitzungstoken liegen im geschützten Speicher von Obsidian, getrennt von den
Plugin-Einstellungen und den erstellten Notizen. Erforderlich ist Obsidian 1.11.4 oder neuer.

Der mitgelieferte Client [garminconnect-js](https://github.com/DynamicsNinja/garminconnect-js)
nutzt inoffizielle Schnittstellen von Garmin Connect. Er lädt außerdem öffentliche OAuth-Anwendungsschlüssel
von `https://thegarth.s3.amazonaws.com/oauth_consumer.json`; an diesen Host werden weder
Zugangsdaten noch Aktivitätsdaten gesendet. Es handelt sich um JSON-Daten, nicht um ausführbaren
Code. Garmin kann diese Schnittstellen ändern oder Anmeldungen begrenzen. Unterstützt werden
derzeit Garmin-Konten auf garmin.com, nicht auf garmin.cn.

Lege mit **Beginn des Garmin-Verlaufs** das erste zu importierende Datum fest. Standard ist vor 90
Tagen. Solange Obsidian läuft, prüft die automatische Synchronisierung Garmin höchstens einmal pro Stunde
im eingestellten Intervall. **Jetzt synchronisieren** fordert sofort eine Aktualisierung an.
Garmin wird auch aktualisiert, wenn der Import der Arbeitsmappe fehlschlägt oder keine Arbeitsmappe gewählt ist.

Aktivitäts-ID, lokales Datum und Uhrzeit, Name, Typ, Dauer, Distanz, durchschnittliche Herzfrequenz
und die Zusammenfassung der Herzfrequenzzonen werden in den Plugin-Daten des Vaults zwischengespeichert und im **Protokoll**, in den Wochennotizen und im
Dashboard angezeigt. GPS-Strecken und vollständige Kontoantworten werden nicht gespeichert. Aktivitäten verwenden
Garmins lokale Startzeit; Einträge nur mit GMT verwenden die Zeitzone des Plans oder ohne Plan deine
lokale Zeitzone. Garmin-Aufzeichnungen markieren manuelle Einheiten nie als erledigt.

Jede erfolgreiche Aktualisierung ersetzt den gewählten Zeitraum, sodass geänderte oder gelöschte
Aktivitäten keine Duplikate erzeugen. Bei einem Fehler bleibt der bisherige Stand mit einer Warnung
sichtbar. **Trennen** löscht die gespeicherten Token und beendet alle Garmin-Anfragen;
zwischengespeicherte Aktivitäten bleiben verfügbar. **Zwischengespeicherte Daten löschen** entfernt den importierten
Aktivitätsspeicher und behält die Verbindungseinstellungen. Erstellte Notizen und Reflexionen
behalten ihren Bearbeitungsschutz.

### Optionale Garmin-Coach-Pläne

Aktiviere **Garmin-Coach-Pläne anzeigen**, um veröffentlichte adaptive Coach-Workouts
der nächsten 28 Tage in den Plänen zusammenzufassen. Die Option ist standardmäßig aus und
muss noch mit einem echten Konto geprüft werden. Vollständige Workout-Schritte, selbst geplante Workouts
und feste Trainingspläne sind ausgenommen. Die aktuelle Vorgabe findest du in Garmin Connect.
Bei einer fehlgeschlagenen Aktualisierung bleiben die zwischengespeicherten Zusammenfassungen mit einer Warnung erhalten. Schaltest du die Option aus,
enden die Coach-Anfragen; Trennen beendet alle Garmin-Anfragen.

## Google-Health-Aktivitäten synchronisieren

Trainings, die in Google Health aufgezeichnet werden, zum Beispiel von einer Fitbit oder
Pixel Watch, kommen über dein Google-Konto. Richte zuerst die Google-Health-App auf deinem
Smartphone mit diesem Konto ein. Wähle dann am Desktop
**Einstellungen → Sports → Quellen → Armbanduhr**, wähle **Google Health** als Gerät und dann **Google Health verbinden** und melde dich
im Browser bei Google an. Sports fragt nur Lesezugriff auf deine Aktivitäts- und Fitnessdaten an.

Anmeldetoken liegen im geschützten Speicher von Obsidian, getrennt von Plugin-Einstellungen
und Notizen. Sports ruft Trainings höchstens einmal pro Stunde bei Google ab, ab
**Google-Health-Verlauf ab** (standardmäßig vor 90 Tagen). Übernommen werden Startzeit, Sportart,
Name, aktive Dauer, Distanz und durchschnittliche Herzfrequenz; Routen werden nie abgefragt.
**Trennen** entfernt die gespeicherte Anmeldung; zwischengespeicherte Aktivitäten bleiben, bis du sie löschst.

Solange die Google-App im Testmodus ist, können sich nur eingeladene Konten verbinden, und Google
verlangt alle 7 Tage eine neue Anmeldung. Einzelheiten stehen in der [Datenschutzerklärung](https://sports.trainvent.com/de/privacy/).

## Trainingsdateien (Apple Watch und andere Uhren)

Die Apple Watch und die meisten anderen Uhren lassen sich nicht direkt verbinden,
können Trainings aber als FIT-, TCX- oder GPX-Dateien speichern. Lege diese Dateien in einen
freigegebenen Cloud-Ordner und füge seinen Freigabelink unter
**Einstellungen → Sports → Quellen → Armbanduhr** in **Cloud-Ordner** ein, nachdem du **Apple Watch und andere** als Gerät gewählt hast.
Unterordner werden mitgelesen.

Für die Apple Watch kann die iPhone-App HealthFit jedes neue Training automatisch in Dropbox speichern.
Gib in Dropbox den Ordner frei, in den HealthFit speichert, und kopiere den Link. Der Link muss
Downloads ohne Anmeldung oder Passwort erlauben. Links von Google Drive, OneDrive und iCloud Drive
funktionieren nicht, weil sich deren Ordner nicht ohne Anmeldung herunterladen lassen.
Polar, Suunto, Coros, Wahoo und Strava bieten ähnliche Exporte.

Am Desktop lädt Sports den Ordner höchstens einmal pro Stunde herunter und liest die Dateien im Speicher;
in deinen Vault wird nichts geschrieben. Sports übernimmt Startzeit,
Sportart, Dauer, Distanz und durchschnittliche Herzfrequenz; Routen und einzelne Trackpunkte
werden nie gespeichert. Herzfrequenzzonen werden aus Dateien nicht importiert. Trainings bleiben
importiert, wenn du ihre Dateien aus dem freigegebenen Ordner löschst. So kannst du alte Dateien
entfernen, damit der Download klein bleibt. Der Ordner-Download ist auf 100 MB begrenzt. Die Aktivitäten
erscheinen überall dort, wo auch andere Uhr-Aktivitäten erscheinen: im Log, in Tages- und Wochennotizen,
Routinen, Diagrammen und im Dashboard. Kommt dasselbe Training von Garmin und aus einer Datei
oder aus zwei Dateien, wird es nur einmal angezeigt. Nicht lesbare Dateien werden mit einer
Warnung übersprungen; andere Aktivitäten bleiben sichtbar.

## Plan abschließen oder wiederherstellen

Wähle in der letzten Planwoche **Plan abschließen** im Dashboard oder führe den
gleichnamigen Befehl aus. Sports erstellt und öffnet `Zusammenfassung.md` mit der Tabelle **Wochenrückblicke**,
den Plankennzahlen und sechs Rückblickfragen. Schreibe deine Antworten unter die Überschriften. Sports
synchronisiert sie mit dem **Planrückblick** in der Arbeitsmappe. Je nach Vorlage
steht er im Blatt **Rückblick** oder **Strategie**. Es erscheint kein
automatisches Popup nach dem letzten Training.

Wähle unten in der Zusammenfassung **Plan archivieren**. Vor der Ablage synchronisiert
Sports den Planrückblick erneut. Unterschiede müssen geklärt werden; Sperren
und Übertragungsfehler stoppen die Ablage. Bei einer schreibgeschützten Freigabe
bleibt die Zusammenfassung in den Notizen. Das ist kein vollständiger Abruf
aller Quellen: Synchronisiere neue Trainingsdaten vorher über das Sync-Symbol.

Als Ziel ist
`Archive/<Planname>` vorgeschlagen; du kannst es ändern. **Abschließen und Notizen verschieben** verschiebt die
aktuellen Notizen dorthin (auch verwaltete Notizen, die an anderer Stelle im Vault liegen), trennt die Arbeitsmappe und beendet den aktiven Plan.

Jeder abgeschlossene Ordner enthält `settings.md` mit dem ursprünglichen Link zur Arbeitsmappe,
den Blattnamen, dem importierten Plan und den Grundlagen der erstellten Notizen. Diese gespeicherten Pläne
sind unabhängig von den 10 rotierenden Sicherungskopien und laufen nicht automatisch ab.
Arbeitsmappe, Uhr-Verbindungen und Plugin-Einstellungen bleiben erhalten.

Ohne aktive Arbeitsmappe findest du **Aus Ordner wiederherstellen** unter **Einstellungen → Sports → Quellen → Arbeitsmappe → Einrichtung**.
Du kannst auch den Befehl **Sports: Aus Ordner wiederherstellen** verwenden. Gib den Archivordner ein
und wähle **Gespeicherten Plan lesen**. Den Link zur Arbeitsmappe kannst du kopieren, ohne wiederherzustellen: Klicke ins Linkfeld und drücke Strg+C (auf macOS Cmd+C).
**Plan wiederherstellen** verschiebt die Notizen zurück und stellt den gespeicherten Plan samt Link wieder her.
Nach erfolgreicher Wiederherstellung entfernt Sports `settings.md` gemäß deinen Obsidian-Löscheinstellungen. Beim nächsten Archivieren erstellt Sports die Datei neu.
Schließe vorher einen aktiven Plan ab; vorhandene Zielordner werden nie überschrieben.
Die Synchronisierung der Arbeitsmappe bleibt pausiert, bis du **Jetzt synchronisieren** wählst. So kannst du
den wiederhergestellten Link vorher prüfen oder ersetzen. Kalender und Uhr werden während dieser Pause und nach dem Archivieren eines Plans weiter synchronisiert. Für einen neuen Plan wählst du stattdessen eine Arbeitsmappe.

Zu Cloud-Downloads, Synchronisierungszeitpunkten und Wiederherstellung siehe [Fehlerbehebung](Fehlerbehebung.md).
