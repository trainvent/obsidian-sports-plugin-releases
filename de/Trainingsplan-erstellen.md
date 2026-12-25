# Eigenen Trainingsplan erstellen

Erstelle im [Sportkatalog](https://trnvnt.com/de/export/#plan) aus deinen Zielen einen Trainingsplan mit Übungsbibliothek, Tagebuch und Rückblick. Du brauchst einen Browser und Excel oder LibreOffice Calc. Die XLSX-Datei bleibt bei der Verarbeitung auf deinem Gerät.

Für ein fertiges Zwölf-Wochen-Raster in XLSX oder ODS nutze die [manuelle Arbeitsmappe](Arbeitsmappe.md). Der Katalog verwendet eine eigene Startvorlage und passt das Tagebuch an deinen Plan an.

## 1. Strategie ausfüllen

- Lade im Katalog die **Startvorlage** herunter und speichere eine Arbeitskopie. Wenn du mit ODS beginnst, speichere die Kopie in Calc vor dem ersten Katalogschritt als XLSX. Für diesen Ablauf brauchst du die Vorlage mit **Strategie** und **Übungsbibliothek**.
- Fülle in **Strategie → Plan** die Plan-ID, den Namen, die Zeitzone, das Startdatum, die Pausen in Sekunden und die Dauer in Wochen aus. Wähle **kg** oder **lb**. Für den Wochenabgleich in Obsidian eignet sich ein Montag als Startdatum.
- Trage unter **Ziele** pro Ziel eine Zeile ein. Woran erkennst du, dass du es erreicht hast? Notiere Ausgangswert, Zielwert und Prüfung.
- Schreibe in **Übungsgruppen** (Spalte G) alle Gruppen dieses Ziels in dieselbe Zelle. Setze hinter jeden Gruppennamen einen Doppelpunkt. Darunter folgt je Zeile eine Übung, von leicht nach schwer. Lasse zwischen Gruppen eine Leerzeile.

Beispiel für das Ziel Muscle-up

```text
Muscle-up:
Klimmzug
Hoher Klimmzug
Unterstützter Muscle-up

Dips:
Barrendip
```

- Lege unter **Bausteine** pro Einheit eine ID, einen Namen und einen Titel fest. Trage in D die Gruppen in Trainingsreihenfolge ein, in E die Ziel-IDs und in F die Wochentage. Trenne mehrere Werte mit Kommas.

| ID | Name | Titel | Übungsgruppen | Ziel-IDs | Wochentage |
| --- | --- | --- | --- | --- | --- |
| A | Zugkraft | Zugkraft und Dips | Muscle-up, Dips | muscle-up | Mo, Do |

**Optionaler Zirkel** · Trage feste Workouts und ihre nummerierten Stationen rechts in der Übungsbibliothek ein. Verwende dieselbe ID und denselben Namen im Baustein. Lasse D frei. Mit einer Formel wie `=$F$15` in F hängst du den Zirkel an die Einheit aus Zeile 15 an. Seine Rundenzahl bleibt konstant.

## 2. Bibliothek erstellen

Speichere die Datei. Wähle im [Katalog](https://trnvnt.com/de/export/#plan) **1 · Übungsbibliothek erstellen**, deine Datei und **Datei vorbereiten**. Kläre bei Bedarf die Variante und wähle zwischen deinem eigenen Namen und dem Katalognamen. Starte den Schritt erneut und lade das Ergebnis herunter.

Für unbekannte Übungen vergibt der Katalog eine lokale ID. Ergänze die grün markierten Angaben in der **Übungsbibliothek**, etwa Einheit, Bewegungsmuster, Schwierigkeit und Zeit pro Einheit. Die Gruppennamen in Strategie sind jetzt mit der Bibliothek verknüpft.

## 3. Trainingsvorgaben eintragen

Fülle unter **Strategie → Trainingsvorgaben** pro Phase die grünen Felder für **Sätze**, **Start je Satz** und **Ziel je Satz** aus. Beispiel für vier Wochen mit drei Sätzen und fünf bis acht Klimmzügen je Satz sind 3 × 5, 3 × 6, 3 × 7 und 3 × 8.

Die längste Gruppe bestimmt die Zahl der Phasen. Plane mindestens eine Woche pro Phase ein. Zusätzliche Wochen gehen zuerst an die früheren Phasen. Kürzere Gruppen behalten ihre letzte Übung. Für eine Phase mit nur einer Woche gilt der Startwert.

**Zusatzgewicht** gilt für die gesamte Phase. Lass das Feld leer, wenn du ohne Zusatzgewicht trainierst. Das Tagebuch übernimmt dann 0. Im Beispiel machst du drei Sätze Barrendips. In der Basis steigerst du dich von 6 auf 8 Wiederholungen, im Aufbau von 8 auf 10. In der Phase „Zielnah“ startest du mit 6 kg Zusatzgewicht wieder bei 6 und steigerst dich auf 10.

Im Blatt **Rückblick** kannst du für jede Woche **Schwerpunkt** und **Wochenziel** eintragen. Lässt du ein Feld leer, erhältst du beim Erstellen des Tagebuchs einen Vorschlag. Du kannst ihn später ändern.

- **Geplante Minuten** summiert die Termine der Woche aus dem Trainingstagebuch automatisch.
- **Schwerpunkt** ist die Übungsgruppe mit den meisten geplanten Sätzen. Feste Zirkel zählen zur Zeit, aber nicht zur Satzzahl.
- **Wochenziel** ist die schwierigste Übung mit einer Steigerung gegenüber der Vorwoche. In der ersten Woche oder ohne Steigerung zählt die schwierigste geplante Übung.

## 4. Tagebuch erzeugen

Berechne die Mappe neu und speichere sie. Wähle im [Katalog](https://trnvnt.com/de/export/#diary) **2 · Trainingstagebuch erstellen** und die Datei mit den ausgefüllten Vorgaben. Wähle **Datei vorbereiten**. Bei Zusatzgewicht wählst du die passende Ausrüstung aus, im Beispiel die **Gewichtsweste** (6–10 kg). Wähle anschließend erneut **Datei vorbereiten** und lade das Ergebnis herunter. Prüfe Termine und Mengen im **Trainingstagebuch** und die **Planübersicht** unter den Trainingsvorgaben.

Bewahre die Datei mit den Vorgaben separat auf. Ein neu erstelltes Tagebuch übernimmt keine früheren Trainingsergebnisse.

## 5. Mit Obsidian verbinden

1. Speichere die fertige Mappe nach der Neuberechnung in deiner Cloud. Verbinde den Dateilink unter **Einstellungen → Sports → Quellen → Arbeitsmappe → Cloud-Datei** und synchronisiere wie in [Sports verwenden](Sports-verwenden.md) beschrieben.
2. Passe im Tagebuch die vorausgefüllten Sätze, Runden und Minuten an. Trage für ausgelassene Sätze und für Training ohne Zusatzgewicht jeweils 0 ein. Wähle bei Bedarf Anstrengung (1–5) und Notizbezug. Erst **Erledigt → Ja** oder `x` zählt als Abschluss.
3. Beantworte unter **Rückblick** die Wochenfragen und nach der letzten Woche den Planrückblick. Berechne die Datei neu, speichere und synchronisiere sie. Zum Zurückschreiben aus Obsidian brauchst du eine unterstützte Freigabe mit Schreibzugriff.

## Optional im Terminal

Mit Node.js ab Version 24 kannst du die beiden Katalogschritte auch im Terminal ausführen. Speichere die ausgefüllte Startvorlage als `Strategy.xlsx`.

```sh
npx sports-plan phase-1 Strategy.xlsx Targets.xlsx
```

Öffne danach `Targets.xlsx`, ergänze die Übungen und Vorgaben wie in Schritt 3, speichere und schließe die Datei. Erzeuge erst dann das Tagebuch.

```sh
npx sports-plan phase-2 Targets.xlsx Training.xlsx
```
