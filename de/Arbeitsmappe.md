# Die Sports-Arbeitsmappe anpassen

**Du möchtest Übungen im Katalog auswählen und dein Tagebuch automatisch erstellen lassen?** Folge der [Anleitung für den Sportkatalog](Trainingsplan-erstellen.md). Dafür gibt es eine eigene Startvorlage.

**Du möchtest direkt in Excel oder LibreOffice Calc planen?** Öffne **Einstellungen → Sports → Quellen → Arbeitsmappe → Einrichtung → Manuell erstellen**. Wähle XLSX oder ODS. Beide Formate enthalten die Formeln für das Tagebuch und die Auswertung.

| Datei | Wann sie passt |
| --- | --- |
| Beispiel-Arbeitsmappe | Du möchtest zuerst sehen, wie Übungen, Zeiten und Ziele zusammenhängen. Alle 48 Einheiten sind geplant und noch offen. |
| Leere Vorlage | Du möchtest eigene Ziele und Übungen in dasselbe Raster eintragen. Das Zahnrad schaltet bei Bedarf den Wochenplan hinzu. |

Die Sprache folgt Obsidian. Unter **Erweitert** kannst du sie für die Arbeitsmappe ändern. Beim Erstellen einer XLSX in Sports kannst du Kilogramm oder Pfund wählen. ODS und die direkt verlinkten Downloads verwenden Kilogramm.

## Das Beispiel in zwei Minuten prüfen

1. Öffne eine Kopie des Beispiels. Schau unter **Strategie → Trainingsvorgaben** in Zeile 24. Für den hohen Klimmzug sind anfangs vier Sätze mit je drei Wiederholungen geplant.
2. Trage im **Trainingstagebuch** in der ersten Einheit unter **Übung A** die Werte 3, 3, 3 und 0 ein. Lass das fünfte Feld frei. Wähle **Erledigt → Ja** und berechne die Mappe neu.
3. In **Berechnungen** zeigt die erste Übung jetzt **Soll 12**, **Ist 9** und **Leistung 75 %**. Der Wert für die gesamte Einheit kann abweichen. Schließe die Testkopie, bevor du mit deinem eigenen Plan beginnst.

## Strategie und Übungsbibliothek ausfüllen

1. **Plan** · Behalte die Formatversion bei. Prüfe Plan-ID, Name, Zeitzone, Startdatum, HF-Zonengrenzen, Pausen, Dauer und Gewichtseinheit. Starte an einem Montag. Das Raster umfasst zwölf Wochen.
2. **Ziele** · Gib jedem Ziel eine eindeutige ID, etwa `muscle-up`. Halte Ausgangswert, Zielwert und Prüfung fest. Trage die zugehörigen Übungsgruppen ein. So kannst du bestimmen, welche Übungen auf der Zielseite erscheinen.
3. **Übungsbibliothek** · Lege jede Variante unter einem eindeutigen Namen an. Erfasse Einheit, Bewegungsmuster, Schwierigkeit von 0 bis 10, Gewichtsfaktor, Sekunden je Einheit, Muskeln und Ausrüstung. Gib Varianten derselben Übungsgruppe eine aufsteigende Progressionsstufe. Verwende für eigene Übungen eine eindeutige ID, etwa `local:armkreisen`.
4. **Ausrüstung** · Ergänze rechts die Geräte mit ID und gegebenenfalls Gewichtsbereich. Bei Übungen und Geräten aus dem Katalog bleibt das Präfix `catalog:` erhalten. Der Quellenlink **Trnvnt** steht ganz rechts.
5. **Bausteine** · Nutze die Zeilen 15 bis 18 für bis zu vier Einheiten pro Woche. Trage jeweils ID, Name, Titel, Übungsgruppen, Ziel-IDs und einen ausgeschriebenen Wochentag ein. Trenne mehrere Gruppen oder IDs mit Kommas. Zeile 19 ist für einen optionalen Zirkel reserviert.

## Trainingsvorgaben festlegen

Fülle unter **Strategie** für jede Phase die passenden Zeilen deines Bausteins aus. Übernimm den exakten Übungsnamen aus der Bibliothek. Die leere Vorlage ergänzt Gruppe und Einheit. Trage **Sätze**, **Start je Satz** und **Ziel je Satz** ein. Für einen konstanten Wert lässt du das Ziel leer. Prüfe beim Anpassen des Beispiels auch die Verknüpfungen nach der Neuberechnung.

| Phase | Baustein A im Beispiel | Barrendips in A |
| --- | --- | --- |
| Basis, Woche 1–4 | Hoher Klimmzug | 3 Sätze mit 6 bis 8 Wiederholungen |
| Aufbau, Woche 5–8 | Klimmzug bis zur Brust | 3 Sätze mit 8 bis 10 Wiederholungen |
| Zielnah, Woche 9–12 | Unterstützter Muscle-up an der Stange | 3 Sätze mit 6 bis 10 Wiederholungen und 6 kg Gewichtsweste |

Das Beispiel kombiniert Kraft am Montag und Mittwoch mit Technik am Dienstag und Freitag. T1 enthält Hand- und Schultermobilität, Handstandhalten und Bärengang. In T2 bleibst du alle zwölf Wochen bei Unterkörperbeweglichkeit, Handstand-Gehen und Schulterblatt-Klimmzügen.

- **Zirkel** · Lege rechts in der Bibliothek das erste feste Workout mit Runden, Arbeitszeit und Pause an. Nummeriere die Stationen unter derselben Workout-ID. Übernimm ID und Namen in Zeile 19 der Strategie und gib die Wochentage der passenden Bausteine an. Im Beispiel folgen fünf Runden Cal-Intervals auf T1 und T2.
- **Wochenplan** · Nutze das optionale Blatt für wiederkehrende Termine wie Schwimmen. Trage Wochentag, Start, Ende und Aktivität ein. Erfasse dieselbe Einheit nur einmal.
- **Rückblick** · Prüfe die geplanten Wochenminuten und ergänze Schwerpunkt und Wochenziel. Unter den zwölf Wochen findest du die sechs Fragen zum Planabschluss.

## Bewertung und Übungsbibliothek

**Berechnungen** reserviert pro Einheit sechs Zeilen für fünf Übungen und ein Workout. Für die Übungen A bis C gibt es jeweils fünf Satzfelder, für D und E jeweils vier. Lass ungenutzte Plätze frei. Im Katalog richtet sich die Zeilenzahl nach dem Plan.

Die geplante Zeit berücksichtigt die Menge, Sekunden je Einheit, Satzpausen und Blockwechsel. Nach dem Abschluss teilt die Tabelle das Ergebnis jeder Übung durch ihr Soll. Die Leistung der Einheit ist der Median der verfügbaren Prozentwerte. Die **Planübersicht** unter den Trainingsvorgaben zeigt geplante und erledigte Einheiten, erfasste Minuten und Leistung.

### Übungsgewichte

Trage bei **Zusatzgewicht** die Last für die Phase und daneben die **Zusatzausrüstung** ein. Ein leeres Gewicht ergibt im Tagebuch 0. Bei der Erfassung steht 0 für Körpergewicht, eine positive Zahl für Zusatzlast und eine negative für Unterstützung. Die Last gilt für alle Sätze der Übung. Die berechnete Intensität berücksichtigt Schwierigkeit und Gewichtsfaktor. Deine persönliche Anstrengung von 1 bis 5 bleibt davon unabhängig.

## Regeln der Arbeitsmappe einhalten

- Behalte Blattnamen, Überschriften, IDs und Formelzellen bei. Trage im Tagebuch nur Änderungen zu den Vorgaben ein. Lass **Erledigt** für künftige Einheiten frei. Mehr dazu unter [Training erfassen](Erfassung.md).
- Berechne die Datei neu, speichere und schließe sie. Verbinde den HTTPS-Dateilink in Sports unter **Quellen → Arbeitsmappe → Cloud-Datei**. Synchronisiere und prüfe die erste Woche. Bei Problemen hilft die [Fehlerbehebung](Fehlerbehebung.md).
- Ältere Dateien mit **Wochenrückblick** und **Strategie → Planrückblick** bleiben nutzbar. Behalte bei laufenden Plänen die bisherige Datei.

## Erfassten Verlauf schützen

Verschiebe nie das Startdatum, ändere nie die Identität einer Einheit und schreibe
erledigtes Training nicht um, wenn du künftige Wochen anpasst. Behalte erledigte
Zeilen, Daten, IDs und Ergebnisse. Hat ein Baustein erledigte Einheiten, behalte
seine Trainingsvorgabe und passe künftige Ziele in den Trainingsvorgaben an.
Routinennamen dürfen sich ändern, ohne den verknüpften Verlauf zu ändern.

Wähle bei einer automatischen Synchronisierung **Änderungen prüfen**.
Vergleiche bei Änderungen an Routinen, Übungen oder Zielzuordnungen die
Arbeitsmappe mit dem bisherigen Stand. **Übernehmen** bestätigt die Änderungen.
**Abbrechen** lässt den bisherigen Plan unverändert.

Wenn abgeschlossene Einheiten abweichen oder fehlen, zeigt Sports die
Unterschiede zum letzten Import. **Arbeitsmappe behalten** übernimmt auch
Löschungen. **Notizen behalten** erhält die betroffenen Einheiten in Obsidian.
Die Trainingsdaten in der Datei bleiben dabei unverändert. Beim nächsten
manuellen Abgleich kannst du erneut entscheiden.

Schreibe Reflexionen außerhalb der importierten Abschnitte. Wenn du einen
solchen Abschnitt bearbeitest, vergleicht Sports die Änderungen mit der
Arbeitsmappe. Vor dem Ersetzen sichert Sports die betroffene Notiz lokal.
