# Die Sports-Arbeitsmappe anpassen

Mit dieser Anleitung füllst du die mitgelieferte Vorlage aus oder passt eine Arbeitsmappe an. Für die tägliche
Erfassung siehe [Erfassung](Erfassung.md), für Notizen und Anbindungen
[Sports verwenden](Sports-verwenden.md).

Öffne in **Einstellungen → Sports** unter **Arbeitsmappen-Anleitung** die Schaltfläche **Anleitung öffnen** und wähle dann einen
Ausgangspunkt. Wähle in den Einstellungen unter **Sprache und Berechnungsgrad** die Sprache und
Berechnungsart. Darunter lädst du die passende leere Vorlage oder das Beispiel
als XLSX oder ODS herunter.

| Option | Inhalt | Wähle sie, wenn |
| --- | --- | --- |
| **Leere Vorlage** (`Training-Vorlage.xlsx`) | Leerer Plan, verknüpftes Trainingstagebuch und Katalogbibliothek | du die empfohlene Vorbereitung per Webseite oder CLI nutzt |
| **Beispiel-Arbeitsmappe** (`Training-Beispiel.xlsx`) | Per CLI vorbereiteter 12-Wochen-Plan mit leeren Ergebnissen | du ein fertiges Beispiel anpassen willst |
| **Direkt-Vorlage** (`Training-Vorlage-Direkt.xlsx`) | Leerer Plan mit direkter Formelextraktion | du vollständig in der Tabelle arbeiten willst |
| **Direkt-Beispiel** (`Training-Beispiel-Direkt.xlsx`) | Derselbe Plan mit direkter Formelextraktion | du die Alternative ohne CLI-Vorbereitung ausprobieren willst |

Alle vier Varianten gibt es als XLSX und ODS, auf Deutsch und Englisch.
Wähle **Teilweise** für die Vorbereitung per Webseite/CLI oder **Maximal** für
Berechnungen direkt in der Tabelle. Verwende ODS mit LibreOffice Calc.
Die aktuellen XLSX-Dateien enthalten das neue Layout, vorbelegte Gewichtsnullen
und den unten beschriebenen Technikplan. ODS-Downloads behalten ihr bisheriges
Layout und ihre Vorgaben; vorhandene ODS-Arbeitsmappen bleiben unterstützt.

Diese Anleitung gilt für beide Dateien. Passe Ziele, Übungen, Zeitplan, Ausrüstung und
Trainingsumfang an, bevor du hochlädst und synchronisierst. Das Beispiel ist keine persönliche
Empfehlung. Sports liest Pläne und Ergebnisse. In eine bearbeitbare Nextcloud-Freigabe
schreibt es Wochenrückblicke und den abschließenden Planrückblick zurück. Trainingsdaten
und Formeln bleiben unverändert (siehe [Wochenrückblick](#wochenrückblick) und [Rückblick am Planende](#rückblick-am-planende)).

**Sprache:** Die deutschen XLSX- und ODS-Vorlagen verwenden deutsche Blattnamen, Abschnittstitel, Spaltenüberschriften und Auswahlwerte.
Sports erkennt die deutschen und die englischen Bezeichnungen unabhängig von der Sprache der Oberfläche.
IDs und ihre Verknüpfungen, Garmin-Typschlüssel und interne Excel-Tabellennamen bleiben stabil.
Alles, was du selbst schreibst – Ziele, Übungen, Titel, Vorgaben, Notizen –, kann in jeder Sprache sein.

## In dieser Anleitung

- [Leere Vorlage ausfüllen](#leere-vorlage-ausfüllen)
- [Arbeitsmappe prüfen](#vor-der-rückgabe-prüfen)
- [Regeln der Arbeitsmappe](#regeln-der-arbeitsmappe-einhalten)
- [Strategie](#strategie), [Wochenplan](#wochenplan), [Trainingstagebuch](#trainingstagebuch) und [Wochenrückblick](#wochenrückblick)
- [Erfassten Verlauf schützen](#erfassten-verlauf-schützen)
- [Bewertung und Übungsbibliothek](#bewertung-und-übungsbibliothek)
- [ODS-Importe](#ods-importe)

## Leere Vorlage ausfüllen

1. Passe in Strategie den Plannamen, die Zeitzone und das Startdatum an einem
   Montag an. Ziele und Bausteine sind optional. Für wiederverwendbare Titel
   füllst du bei einem Baustein ID, Name, Titel und Vorgabe gemeinsam aus.
2. Nutze die zwölf Trainingswochen-Zeilen in ihrer Reihenfolge. Trage
   Wochennummer, Phase und Fokus ein; Start folgt dem Startdatum des Plans.
   Übungszeilen kommen in A, B, T1 und T2. Trainingstagebuch behält sein kompaktes
   Layout und die verknüpften Plan- und Titelfelder. Leere Pläne erzeugen keine
   datierten Einheiten. Eigene datierte Zeilen kannst du auch direkt eintragen.
3. Jede Übung bekommt eine echte eigene Zeile, etwa
   `A) Klimmzug: 4 x 6`. Aufwärmen, Pausen und sonstiger Text gehören in Notizen.
   Ergebnisfelder bleiben bis zum Training leer. Die Bibliothek gibt ihre Einheit vor.
4. Wähle die Vorbereitung per Webseite/CLI oder die unten erklärte Direkt-Datei.
   Fülle Bewertung nicht zusätzlich von Hand. Nach Planänderungen bereitest du
   die empfohlene Datei erneut vor; Ergebnis- und Gewichtsänderungen werden direkt berechnet.
5. Wiederkehrende Aktivitäten kommen in Wochenplan, ohne zusätzliche Kopien in
   Trainingstagebuch. Die leere Vorlage hat keine vorgegebenen Aktivitäten oder Ausrüstung.
6. Neu berechnen, speichern und prüfen; anschließend hochladen und Jetzt synchronisieren wählen.

Beide Formate behalten sechs Blätter, verknüpfte Eingabeplätze und eine
kuratierte Bibliothek. Behalte Abschnittsnamen, Überschriften, native Tabellen
und Formeln. Nicht genutzte Daten bleiben leer.

## Optionale Abschnitte und Blätter

Optional heißt, dass ihre **Nutzung** abgelehnt werden kann, nicht dass vorhandene Struktur gelöscht werden soll.
Behalte jeden mitgelieferten Abschnitt und jedes Blatt, solange das Entfernen nicht ausdrücklich gewünscht ist.
Melde, welche Funktionen eingerichtet, ungenutzt oder offen sind. Wähle nicht stillschweigend eine reduzierte Arbeitsmappe.

| Bereich | Wenn ungenutzt | Wenn genutzt |
| --- | --- | --- |
| Ziele und Bausteine | Bezeichnungen und Überschriften behalten; ungenutzte Daten leer lassen | Ziele, Vorgaben und ihre ID-Verknüpfungen ausfüllen |
| Trainingswochen | Bezeichnungen und Überschriften behalten | Wochendaten, Fokus, Ziele und Minuten ausfüllen |
| Planübersicht | Überschriften Kennzahl/Wert und Bezeichnungen behalten | Zusammenfassungsformeln passend zum Plan ergänzen; nicht erfasste Leistung bleibt leer |
| Planrückblick | Überschriften Frage/Antwort und Fragen behalten | Künftige Reflexionen leer lassen; nützliche Entscheidungen festhalten, ohne Ergebnisse zu erfinden |
| Wochenplan | Wochentage und Überschriften behalten; Aktivität nur leer lassen, wenn kein Zeitplan vereinbart ist | Wiederkehrende Aktivitäten eintragen und angeben, wo Ergebnisse erfasst werden |
| Bewertung | Titel, Überschriften, native Tabelle und vorhandenen Einstellungsbereich behalten | Vereinbarte Berechnungen und gespeicherte Ergebnisse ergänzen; keine erfundene tatsächliche Leistung |
| Übungsbibliothek | Überschriften für Übungen, Ausrüstung und Intervalle behalten | Tatsächlich genutzte Referenzen ergänzen, Bewertungen nur, wenn die Bewertung sie braucht |
| Trainingstagebuch Gewicht | In XLSX ohne Zusatzlast die Vorgabe 0 kg beibehalten | kg für den Abschnitt eintragen und vor dem Erledigen auf das verwendete Gewicht ändern |

Nicht genutzte Cal-Intervals- oder Satzeingaben können leer bleiben, ohne ihre Überschriften zu löschen.
Ist ein Entfernen oder ein neues Erfassungslayout gewünscht, prüfe vor der Änderung Formeln, Tabellenbereiche,
Gültigkeitsregeln und Importzuordnungen.

### Mit einem Chatbot ausfüllen

Hänge die Arbeitsmappe und diese Anleitung an. Zum Beispiel:

```text
Nutze Arbeitsmappe.md, um die angehängte Arbeitsmappe Training-Vorlage für meine Bedürfnisse auszufüllen.
Frage nach fehlenden Zielen, verfügbarer Zeit, Erfahrung, Ausrüstung und Ausgangsniveau.
Vereinbare wiederkehrende Aktivitäten und ob bzw. wie Intensität und Bewertung berechnet werden.
Behalte alle Blätter, Tabellen, Abschnittsbezeichnungen, Überschriftenzeilen, Formatierungen und
Eingabehilfen. Behalte die vorhandenen Blatt-, Abschnitts- und Spaltennamen sowie die Auswahlwerte bei.
Lass ungenutzte Daten leer; lösche keine Struktur, außer ich verlange es.
Erfinde keine erledigten Workouts, gemessenen Ausgangswerte, Ausrüstungsgewichte oder Ergebnisse.
Lass künftige Ist-Werte leer. Berechne und speichere alle Formeln, die du ergänzt.
Prüfe die gesamte Arbeitsmappe gegen die ursprüngliche Vorlage, auch ungenutzte Bereiche.
Gib die Arbeitsmappe mit einer kurzen Liste der eingerichteten und ungenutzten Funktionen,
Annahmen und fehlenden Angaben zurück. Bezeichne den Plan nicht als fertig, solange
gewünschte Funktionen fehlen.
```

### Vor der Rückgabe prüfen

Vergleiche jedes mitgelieferte Blatt mit dem Original, einschließlich aller Abschnitte in Strategie,
der Überschriften und Tabellen in Bewertung, der Abschnitte in Übungsbibliothek und der Weight-Felder in Trainingstagebuch. Behalte native Excel-Tabellen
und ihre Überschriftenbereiche, nicht nur den sichtbaren Text. Schreibe unter die Überschriften;
Ausrüstung gehört unter die Spaltenüberschriften, nicht in die Titel- oder Überschriftenzeile.

Prüfe Datumsangaben und stabile Verweise auf Einheiten und Teile, den vereinbarten wiederkehrenden Zeitplan,
die Ausrüstung und die Abdeckung von geplanter Intensität und Bewertung. Prüfe, dass Aktivitäten aus Wochenplan
nicht zusätzlich als Einheiten in Trainingstagebuch angelegt wurden. Bewertungszusammenfassungen gehören nur zu
Einheiten in Trainingstagebuch; lege keine Trainingstagebuch-Zeilen an, nur um eine wiederkehrende Aktivität zu bewerten. Erfinde
keine Lastzeilen für Bänder und schreibe keine künftigen Rückblicke, nur um leere Zellen zu füllen.
Ist die Bewertung aktiv, prüfe, dass jede datierte Einheit ihre vorgesehene Zusammenfassung hat. Eine
künftige Einheit kann geplante Intensität und Geplante Messwerte haben; ihr Ergebnis und
ihre Leistung bleiben leer, Erfasste Messwerte ist 0. Teste eine erledigte Einheit in einer
Wegwerfkopie: Ergebnisse, Leistung und Abdeckung müssen sich korrekt aktualisieren und speichern lassen.
Prüfe, dass gelöschte Ergebnisse wieder leer werden statt zu einer erfundenen Null.

Bei einem bestehenden Plan bewahrst du außerdem den erfassten Verlauf. Melde fehlende Angaben oder
nicht unterstützte Messgrößen, statt die betroffene Tabelle zu löschen. Ein erfolgreicher Import
allein heißt nicht, dass die gewünschte Arbeitsmappe vollständig ist.

## Das ausgefüllte Beispiel lesen

Das ausgefüllte Beispiel hat drei wöchentliche Kraft- und Bewegungseinheiten und optional
leichtes Techniktraining. Im XLSX-Beispiel verbindet jede T-Einheit Technik
mit fünf Runden Cal-Intervals, auch in Entlastungswochen. Die Wochen 4 und 8 reduzieren
den Umfang; in Woche 12 wird getestet. XLSX-Gewichtsfelder sind mit 0 kg vorbelegt.
Ändere sie für Zusatzlast oder Unterstützung; unbekannte Last lässt du leer.

Der Plan-Text für A/B in Trainingstagebuch verweist auf die Blöcke der jeweiligen Woche in **Strategie!H:I**.
Ändere diese Blöcke, um den gemeinsamen Übungstext zu ändern. Aufwärm- und Pausenhinweise
bleiben in Trainingstagebuch. Im empfohlenen Weg bereitest du die Mappe nach
einer Änderung dieser Vorgaben erneut vor. Direkt-Dateien aktualisieren die
Zielwerte in Bewertung sofort; erfasste Satzeingaben bleiben unverändert.

## Farbschlüssel der Beispiel-Arbeitsmappe

| Farbe | Bedeutung | Verwendung |
| --- | --- | --- |
| Grün, abwechselnde Töne | Eingabezellen | Trainingswerte eintragen oder anpassen. |
| Weiß / hellgrau, abwechselnde Töne | Referenzangaben und Formeln | Den Plan lesen und Formeln erhalten. |
| Neutrales Blaugrau | Überschriften | Strukturelle Spaltennamen behalten; Namen der Übungsgruppen sind anpassbar. |

Eingabe- und Referenzbereiche wechseln die Zeilenfarbe, damit du einer Einheit
über das ganze Blatt folgen kannst. Farben sind Hinweise, keine Zugriffsbeschränkungen.

In **Trainingstagebuch** sind tatsächliche Minuten, Einheit erledigt, die Eingaben der Übungsgruppen, Cal-Intervals, Notizen,
Notizthema und die Anstrengung bearbeitbar. Datum, Plan, Titel und geplante Minuten bleiben
neutral. In **Wochenplan** sind Start- und Endzeit, Aktivität, Erfasst mit und Notizen
grün; die berechnete Spalte Minuten und alle Überschriften bleiben neutral.

## Regeln der Arbeitsmappe einhalten

- Speichere als `.xlsx` oder `.ods`, kleiner als 5 MB. Füge keine Makros oder externen Arbeitsmappen-Verknüpfungen hinzu.
- Behalte die Blätter **Strategie**, **Wochenplan** und **Trainingstagebuch**. Wähle unter **Einstellungen → Sports → Quellen → Arbeitsmappe → Blätter**
  **Strategie** als Strategie-Blatt und **Trainingstagebuch** als Erfassungsblatt.
  Wähle unter **Quellen → Zeitplan** **Wochenplan** als Wochenplan-Blatt. Jede Zuordnung erwartet den genauen
  Blattnamen; lass eine Zuordnung leer, um diesen Import abzuschalten. Ältere Arbeitsmappen mit **Training log** werden weiter unterstützt.
- Abschnittsnamen stehen allein in Spalte A, ihre genauen Überschriften in der nächsten Zeile.
  Ein Abschnittsname allein in Spalte A beginnt die nächste Tabelle. Füge keine Leerzeilen
  innerhalb einer Tabelle in Strategie ein; sie beenden die Tabelle.
- Setze keine dekorativen Titel, Legenden oder Kommentare in die Datentabellen.
  Zusätzliche Spalten in Trainingstagebuch müssen den unten genannten unterstützten Namen folgen.
- Halte Bezeichner eindeutig und nicht leer. Verwende einfache IDs wie `zug-kraft`.
  Behalte Verweise bei, wenn du IDs in einem neuen, noch nicht erfassten Plan änderst.
- Verwende echte Datumswerte im Format `yyyy-mm-dd` oder ausdrücklichen Text `JJJJ-MM-TT`. Verwende
  nichtnegative Zahlen für Minuten. Leer bedeutet nicht erfasst, nicht null.
- Die leere Vorlage hat keine Zellformeln. Ergänzt du Formeln oder passt das
  ausgefüllte Beispiel an, berechne und speichere ihre Ergebnisse, bevor du die
  Datei zurückgibst. Das Plugin liest gespeicherte Werte, keine Formelausdrücke.

## Strategie

Die XLSX- und ODS-Vorlagen und die ausgefüllten Beispiele enthalten diese Abschnitte und Überschriften.
Lass Daten ungenutzter Abschnitte leer; entferne Struktur nur auf Wunsch:

| Abschnitt | Überschriften |
| --- | --- |
| Plan | `Formatversion`, `Plan-ID`, `Planname`, `Zeitzone`, `Startdatum`, `HF-Zonengrenzen (bpm)` |
| Ziele | `Ziel-ID`, `Titel`, `Zielwert`, `Ausgangswert`, `Prüfung`, `Kategorie`, `Garmin-Typen` |
| Bausteine | `Baustein-ID`, `Name`, `Titel`, `Trainingsvorgabe`, `Ziel-IDs` |
| Trainingswochen | `Woche`, `Beginn`, `Phase`, `Schwerpunkt`, `Wochenziele`, `Steigern wenn`, `Minuten`, `A`, `B`, `T1`, `T2` |
| Planübersicht | `Kennzahl`, `Wert` |
| Planrückblick | `Frage`, `Antwort` |

**Plan:** genau eine Zeile. `Formatversion` bleibt `1`. Verwende eine gültige IANA-Zeitzone
wie `Europe/Berlin`. Wähle eine stabile `Plan-ID`; wechselt die ID eines importierten Plans,
muss der zwischengespeicherte Plan gelöscht werden. `Startdatum` bleibt in **E3**. Wähle einen
Montag, bevor du Verlauf erfasst. Vom Plugin erstellte Arbeitsmappen beginnen am nächsten Montag im
lokalen Kalender und verwenden deine lokale Zeitzone.

`HF-Zonengrenzen (bpm)` enthält vier aufsteigende Grenzen mit Leerzeichen,
zum Beispiel `120 140 160 180`. An der Grenze beginnt die nächste Zone: unter 120
ist Zone 1, 120–139 ist Zone 2 und so weiter. Fehlen erfasste Zonenzeiten, schätzt
Sports die Zone aus der durchschnittlichen Herzfrequenz je Trainingseinheit.
Damit lassen sich keine Zeiten je Zone rekonstruieren. Erfasste Zonenzeiten haben
Vorrang; ein leeres Feld zeigt nur erfasste Zonen.

**Ziele:** Verwende `Aufbauziel` für Fähigkeiten, die du erreichen willst (in den Notizen „Entwicklung“), oder `Erhaltungsziel` für Fähigkeiten,
die du erhalten willst („Erhaltung“). Ausgangswerte und Ergebnisse müssen echte Angaben sein; erfinde keine
Messwerte oder Erfolge.

Jedes Ziel erzeugt eine Notiz `Ziele/<Ziel-ID>.md` im eingestellten Sports-Notizordner.
Halte die ID stabil, damit Rückblicke beim Umbenennen eines Ziels erhalten bleiben. Der
Rückblicksbereich liegt außerhalb des erstellten Abschnitts und bleibt bei jeder Synchronisierung erhalten.
Zielkategorie und Garmin-Typen erscheinen in den Notizeigenschaften;
Ausgangswert, Ziel und Teststandard stehen im Text. Diese Eigenschaften folgen bei der Synchronisierung der
Arbeitsmappe. Ändere ihre Werte in Strategie; andere eigene Eigenschaften bleiben erhalten.

Erfasste Ergebnisse und Garmin-Aktivitäten sind unabhängige Quellen, die jedem Ziel zur Verfügung stehen.
Ergebnisse werden über ID oder Titel des Ziels sowie die Aliase für Muscle-up, HSPU und Pistol zugeordnet,
wenn es genau eine eindeutige Zuordnung gibt. Nicht leere Ergebnisse werden mit Datum, Status der Einheit
und gemeinsamen Notizen übernommen.

- `Garmin-Typen`: kommagetrennte, stabile Garmin-Typschlüssel. `running`
  passt zu Laufen, Bahn-, Trail-, Indoor- und Laufbandlauf sowie unterstützten Laufvarianten.
  `swimming` passt zu Schwimmen im Becken und im Freiwasser. Andere Schlüssel müssen genau passen.
  Aktivitätsnamen wie `Laufen` bestimmen die Zuordnung nicht. Ohne ausdrückliche
  Zuordnung werden Ziele erkannt, die als running oder swimming benannt oder gekennzeichnet sind.
  Eigene Ziele sollten ausdrückliche Typschlüssel verwenden, damit nichts aus dem Zieltext geraten wird.
- Ein Laufziel der Entwicklung kann `Laufen Ergebnis` und `running` haben; ein Schwimmziel
  der Erhaltung `Schwimmen Ergebnis` und `swimming`. Die passende Ergebnisspalte muss in Trainingstagebuch existieren.
- Das Beispiel enthält Schwimmen als Ziel der Erhaltung. Seine Ausgangsroutine ist eine
  Hintergrundangabe, keine erfasste Leistung und keine Änderung an Wochenplan.

**Bausteine:** `Baustein-ID` bezeichnet einen Trainingsblock. `Baustein` im
Trainingstagebuch verweist auf diese ID. `Name` ist der Name der Routinen-Notiz,
ohne Pfad oder `.md`-Endung; `T` mit `Technik` erzeugt zum Beispiel
`Routinen/Technik.md`. `Titel` beschreibt das Training. Halte Namen eindeutig.
In `Ziel-IDs` trennst du vorhandene Ziel-IDs mit Kommas, etwa `muscle-up, pistol`.
Eine Versionsspalte brauchst du nicht.

**Trainingswochen:** Verwende eindeutige positive Wochennummern und eindeutige Montage als Beginn.
Im ausgefüllten Beispiel verweisen die Start-Formeln auf `$E$3`; behalte oder passe sie
an, wenn du dieses Beispiel nutzt. In der formelfreien Vorlage trägst du ausdrückliche Startdaten ein.
`Minuten` ist das Zeitbudget für manuelles Training;
wiederkehrende Aktivitäten sind getrennt. `A` und `B` enthalten Kraftvorgaben,
`T1` und `T2` die beiden Technikvarianten der Woche; beide gehören zu Baustein T, im aktuellen XLSX-Beispiel einschließlich Cal-Intervals. X bezeichnet
den festen Zirkel in Übungsbibliothek; eine zusätzliche Einheit ist dafür nicht nötig. Diese Spalten speisen die Plan-Formeln in Trainingstagebuch. Benennst du Blöcke um oder ergänzt
weitere Blockspalten, musst du auch die Formeln in Trainingstagebuch anpassen. Das Plugin
importiert A, B, T1 und T2 als Wochenvorgaben. Für andere Blöcke steht die vollständige Beschreibung
in Bausteine und im Plan in Trainingstagebuch.

## Wochenplan

`Wochenplan` bleibt in A1, diese Überschriften in Zeile 2:

`Wochentag`, `Startzeit`, `Endzeit`, `Minuten`, `Aktivität`, `Erfasst mit`, `Notizen`.

Verwende Wochentagsnamen (`Montag` bis `Sonntag` oder die englischen Entsprechungen). Weitere Zeilen können den Tag wiederholen oder ihn leer lassen,
dann gilt der vorherige Tag. Eine leere Aktivität erzeugt keinen Termin; leere Reservezeilen
sind erlaubt. Verwende native Tabellenzeiten im Format `hh:mm` oder Text `HH:mm`.
Bei Textzeiten ersetzt du die Formel für die Dauer durch eine positive Zahl.
Die Formel im Beispiel verwendet native Zeiten, lässt unvollständige Zeiten leer und
unterstützt Aktivitäten über Mitternacht. Gleiche Start- und Endzeiten ergeben null und müssen
für eine Aktivität korrigiert werden. Halte die Dauer positiv oder leer; eine fehlende gespeicherte Dauer
kann beim Import aus gültigen Start- und Endzeiten abgeleitet werden.

Wiederkehrende Aktivitäten sind geplante Termine, keine erledigten Einheiten. Sie erscheinen in
der Strategienotiz; aktiviere **Zeitplan anzeigen** für Dashboard und Wochennotizen.
Führe den Wochenplan nur in Wochenplan. Bei älteren Arbeitsmappen mit einem Abschnitt `Wochenplan` in Strategie wählst du
**Strategie** auch als Wochenplan-Blatt. Importiert wird nur der gewählte Zeitplan.

## Trainingstagebuch

Die aktuellen XLSX-Arbeitsmappen verwenden eine Zeile pro manueller Einheit und
drei Überschriftenzeilen: Trainingstagebuch über die volle Breite, die
Übungsgruppen und die Spaltenbeschriftungen. Bestehende Arbeitsmappen mit zwei
Überschriftenzeilen werden weiterhin unterstützt.
In XLSX reichen Titel über ihre Tabellenbreite; Zellen sind oben links
ausgerichtet. Datenzeilen sind je Tabelle gleich hoch, Titel und
Spaltenüberschriften bekommen die für ihren eigenen Text benötigte Höhe.
Die aktuellen Downloads verwenden in leerer Vorlage und Beispiel die Gruppen A–E.
Ältere Vorlagen können nur A/B/C enthalten.
Diese Gruppennamen, Cal-Intervals und fünf nummerierte Satzfelder sind Beispiele, keine vorgeschriebenen
Übungsnamen oder Grenzen. Behalte dieses Layout beim Ausfüllen der Vorlage; für einen Umbau siehe
[Erfassung](Erfassung.md#andere-trainingstagebuch-layouts).

| Feld | Spalten der aktuellen Downloads |
| --- | --- |
| Datum, Baustein, Plan, Titel, Geplante Minuten, Tatsächliche Minuten | A–F |
| Einheit erledigt | G |
| Satzeingaben 1–5 für A/B/C | H–L, N–R, T–X |
| Satzeingaben 1–5 für D/E | Z–AD, AF–AJ |
| Gewicht je Gruppe | M, S, Y, AE, AK |
| Runden Cal-Intervals | AL |
| Notizen, Notizthema | AM–AN |
| Geplante Intensität, Anstrengung | AO–AP | AC–AD |

Für XLSX und ODS gelten dieselben Spaltenpositionen. Behalte Gruppenüberschriften und
die Ausrichtung der Unterspalten bei, wenn du Felder ergänzt oder verschiebst.

**Identität einer Einheit:** Datum und Baustein bezeichnen eine Einheit, sofern du keine
ausdrückliche Einheit-ID ergänzt. Verwende eigene stabile IDs für Einheiten mit gleichem Datum und
Baustein. Baustein verweist auf eine `Baustein-ID` in den Bausteinen von Strategie. Ein leerer Baustein oder `empty` bedeutet keinen verknüpften Strategieteil.

**Plan:** Jede Übung steht in einer eigenen echten Zeile, ihr Gruppenname passt zu
den Eingabespalten. Trainingseinheit Baustein A/B und die Übungsgruppen A–E sind getrennte Bezeichnungen.
Aufwärmen, Tempo, Pausen und andere Anweisungen stehen in eigenen Zeilen:

```text
18:00; 5 Minuten aufwärmen.
A) Kniebeuge mit Band: 3 x 10
B) Vorgebeugtes Rudern mit Band: 3 x 10
C) Brustpresse mit Band: 3 x 10
60 Sekunden Pause zwischen den Sätzen.
```

Ein optischer Umbruch ist kein Zeilenwechsel. Prüfe, dass jede Vorgabe im Vergleich die
gewünschte Gruppe, Satzzahl, Einheit und den Zielwert ergibt. Für Zeiten erkennt Sports `s`, `Sek.`, `Sekunden`, `min` und `Minuten`,
für Runden `Runden`. Die leere Vorlage hat keine automatischen Daten oder Vorgaben; trage sie direkt ein oder baue
Formeln für deinen eigenen Plan.

**Erledigt-Status:** Die mitgelieferten Dateien verwenden Einheit erledigt und haben keine Spalte Status.
Andere Layouts können Status verwenden: `Geplant`, `Begonnen`, `Abgeschlossen`, `Ausgelassen`
oder `Abgesagt`. Erledigt-Markierungen je Übung erfassen Übungsergebnisse, ohne die
Einheit zu erledigen. Ohne ausdrückliches Erledigt gelten erfasste Ergebnisse als
`Begonnen`. Erfassungsregeln und die Ziele von Notizthema stehen unter
[Erfassung](Erfassung.md#eine-einheit-in-der-mitgelieferten-arbeitsmappe-erfassen).

## Wochenrückblick

Das Blatt **Wochenrückblick** enthält eine Zeile pro Woche mit deinem Wochenrückblick.
**Wochenbeginn** ist der Montag der Woche. Die übrigen Spalten entsprechen den Abschnitten
der Wochennotiz: **Was besser wurde**, **Erholung und Wohlbefinden**, **Wiederholen oder
steigern** und **Was ich anpasse**. **Reflektiert** (WAHR oder FALSCH) entspricht der
Eigenschaft `reviewed` der Notiz, die das Dashboard als reflektiert anzeigt. Jeder Stichpunkt der Notiz ist eine Zeile in der Zelle. Nur die Rückblick-Spalten
und **Reflektiert** sind grüne Eingabezellen.

Im Beispiel sind **Wochenbeginn**, **Programmwoche** und **Phase** Formeln, die auf
**Strategie → Trainingswochen** verweisen; das Blatt folgt also deinem Startdatum. In der
leeren Vorlage sind diese Zellen zunächst leer; Sports füllt sie bei der ersten
Synchronisierung aus deinen Trainingswochen.

Sports hält das Blatt und deine Wochennotizen gleich:

- Ein Rückblick in der Notiz erscheint im Blatt und umgekehrt. Synchronisiert werden nur Wochen,
  die das Blatt enthält oder die Strategie plant.
- Eine Zeile für eine Woche ohne Notiz legt die Wochennotiz an.
- Löschst du einen Rückblick auf einer Seite oder änderst du denselben Abschnitt vor der
  nächsten Synchronisierung auf beiden Seiten unterschiedlich, ändert Sports keine Seite. Es
  zeigt diese Rückblicke mit beiden Fassungen, und du wählst für alle **Notizen behalten**
  oder **Arbeitsmappe behalten**.

Zum Schreiben ins Blatt braucht Sports einen Nextcloud-Freigabelink, der Bearbeiten erlaubt.
Bei einer passwortgeschützten Freigabe trage das Passwort unter **Einstellungen → Sports →
Quellen → Arbeitsmappe → Freigabe-Passwort** ein. Beim Wochenrückblick ändert Sports nur dieses Blatt und prüft den
Rest der Datei vor dem Hochladen. Solange die Datei in Nextcloud Office geöffnet ist, prüft
Sports jede Minute erneut und aktualisiert sie, sobald du sie schließt. Nextcloud behält frühere Versionen der Datei, falls du zurück musst. Andere Links
übernehmen das Blatt nur in deine Notizen. Schreiben funktioniert mit XLSX- und ODS-Arbeitsmappen.
Sports schreibt nur die Rückblick-Zellen, füllt leere Bezugszellen und ergänzt nur Zeilen für
Trainingswochen der Strategie, die noch fehlen. Rückblicke anderer Wochen bleiben in deinen Notizen.
Formeln und die Reihenfolge bestehender Zeilen ändert es nie.

Für eine bestehende Arbeitsmappe füge ein Blatt **Wochenrückblick** mit den obigen
Spaltentiteln in einer Zeile hinzu. Unter **Wochenrückblick-Blatt** kannst du einen anderen
Namen wählen oder das Feld leeren, um die Synchronisierung auszuschalten.

## Erfassten Verlauf schützen

Verschiebe nie das Startdatum, ändere nie die Identität einer Einheit und schreibe
erledigtes Training nicht um, wenn du künftige Wochen anpasst. Behalte erledigte
Zeilen, Daten, IDs und Ergebnisse. Hat ein Baustein erledigte Einheiten, behalte
seine Trainingsvorgabe und passe künftige Ziele in Trainingswochen an.
Routinennamen dürfen sich ändern, ohne den verknüpften Verlauf zu ändern.
Fehlende erledigte Einheiten bleiben erhalten. Stabile, ausdrückliche
Einheit-IDs machen diese Prüfungen zuverlässiger.

Schreibe Reflexionen in Obsidian außerhalb der erstellten Abschnitte. Die Synchronisierung schützt diese
Abschnitte vor versehentlichen Änderungen; Pläne änderst du in der Arbeitsmappe.

## Bewertung und Übungsbibliothek

Die empfohlenen XLSX-Dateien werden mit der Katalog-Webseite oder CLI vorbereitet.
Dabei wird der Plan aus Trainingstagebuch gelesen, über genaue Bibliotheks-IDs
zugeordnet und Bewertung gefüllt. Nach Änderungen an Übungen, Sätzen oder Zielen
bereitest du die Mappe erneut vor. Ergebnisse, Gewichte und Bibliotheksfaktoren
werden weiterhin direkt in der Tabelle berechnet.

Die Direkt-Dateien übernehmen Planänderungen innerhalb der Tabelle. Sie nutzen
dieselbe Bibliothek und dieselben Bewertungsregeln wie das CLI-Beispiel. Ihr
Layout unterstützt 48 Einheiten, die Plätze A–E mit jeweils bis zu fünf Sätzen
und ein festes Workout mit vier Stationen. Behalte die reservierten
Bewertungszeilen in ihrer Reihenfolge. Eingeklappte Spalten derselben Übungszeile
enthalten die Leseschritte; lasse diese Formeln stehen. Vor dem Synchronisieren
neu berechnen und speichern. Bei Abweichungen bleibt die CLI die Referenz.

Jedes Datum hat sechs feste Berechnungsplätze (A–E und das feste Workout),
gefolgt von einer Leerzeile. Nicht genutzte Plätze bleiben leer.

Bewertung enthält die Übungsberechnung in **A:Q** und daneben die
Einheitenübersicht in **S:X**, mit einer Zeile pro Einheit. In **C** steht die
genaue Übungs-ID, in **D:G** stehen Einheit, Sätze, Menge und Gesamtziel.
**H:I** zeigen Ergebnis und Übungsleistung. **J:O** enthalten Schwierigkeit, kg,
Gewichtsfaktor, Intensität mit Last, Satzgewichtung und Beitrag. Die
Einheitenübersicht liefert geplante Intensität, Median der Leistung und
erfasste/geplante Messwerte. Trainingstagebuch verweist auf diese Zusammenfassung.
Datum und Titel bleiben mit Trainingstagebuch verbunden.

Übungsleistung ist Ergebnis ÷ Ziel × 100, gerundet auf eine Nachkommastelle.
Ein Ergebnis zählt erst, wenn Einheit erledigt gesetzt und mindestens ein
Ergebnis eingetragen ist. Null zählt als Ergebnis; leer bleibt unerfasst.
Anstrengung ist eine getrennte, freiwillige Einschätzung nach dem Training.

### Übungsbibliothek und Zusatzlast

Die Bibliothek enthält die kuratierte Katalogauswahl des Beispiels, nicht den
gesamten Katalog. Die Haupttabelle nutzt **A:H**: Übung, Einheit, genaue ID,
Kraftrichtung, numerische Schwierigkeit, Gewichtsfaktor, primäre und sekundäre
Muskeln. IDs bleiben beim Übersetzen von Namen erhalten. Unbekannte oder
mehrdeutige Zuordnungen müssen geklärt werden; es wird nicht geraten. Eigene
Übungen können eindeutige lokale IDs verwenden.

Feste Workouts stehen in **L1:S3**, Stationen in **L6:T11**, Ausrüstung in
**L14:P16** und Ressourcen in **V1:Y3**. Das Beispiel verwendet
**workout_fixed_1** für Cal-Intervals. Behalte diese ID beim Ersetzen der vier
Stationen. Im Plan kannst du sie direkt verwenden: `workout_fixed_1: 5 Runden`.

Im Beispiel verbindet jede T-Einheit Technik und Cal-Intervals. Beide
Technikspalten in Strategie enden mit `Cal-Intervals`; das bedeutet fünf Runden,
auch in Entlastungswochen. Das Trainingstagebuch übernimmt die gesamte Vorgabe
aus Strategie. Ausdrückliche Rundenzahlen bleiben für bisherige Pläne und andere
Workouts möglich.

Schwierigkeit und Gewichtsfaktor sind bearbeitbare Planungsannahmen, keine
Messungen der körperlichen Beanspruchung. Einheiten und Zählweisen je Seite
kommen aus der Bibliothek. Ergänze keine erfundenen Zahlen, nur um einen
Unbekannt-Hinweis loszuwerden.

### Übungsgewichte

Nutze das Gewichtsfeld neben den Sätzen: positive kg für Zusatzlast, negative
kg für geschätzte Unterstützung und null für ausdrücklich ununterstützte Arbeit.
Unbekannte Last bleibt leer. Notizen können das Band oder eine Unterstützung
beschreiben. Eine leere Last erzeugt keinen erfassten Nullwert; die geplante
Bewertung kann mit der unbelasteten Grundschwierigkeit rechnen. Cal-Intervals
bleibt ungewichtet.

### Einheiten für Dauer

Trage Ergebnisse als Zahlen in der Bibliothekseinheit ein: Wiederholungen,
Sekunden, Meter oder Runden. Bei Sekunden steht beispielsweise `120` für zwei
Minuten. Jede Übung bekommt eine Planzeile, etwa `A) Klimmzug: 4 x 6`.
Unterschiedliche Satzvorgaben können als `A) Klimmzug: 8/6/4` stehen. Ein festes
Workout erhält eine eigene Zeile ohne Platzbuchstaben. Widersprüchliche
Einheitenzusätze und nicht unterstützte Planzeilen müssen korrigiert werden.

### Formel für lastangepasste Intensität

Zusatzlast multipliziert die Grundschwierigkeit mit `1 + kg × Faktor`.
Unterstützung teilt sie durch `1 + ABS(kg) × Faktor`. Jeder Wert wird auf 10
begrenzt. Die Intensität einer Einheit ist das nach Sätzen gewichtete Mittel,
gerundet auf eine Nachkommastelle. Workout-Runden vervielfachen die Stationszahl.
Die Stationsintensität wird nach Arbeitszeit gewichtet, ohne Pausen. Fehlende
Bewertungsdaten lassen den Wert offen.

### Rückblick am Planende

Unten in Strategie zeigt **Planübersicht** geplante und erledigte Einheiten,
erfasste manuelle Minuten und den Median der erfassten Leistung. **Planrückblick** hat sechs
kurze Antwortfelder für Zielfortschritt, was funktioniert hat, Änderungen, Erholung, Beobachtungen zur Last
und den nächsten Plan. Als erledigt zählt **Einheit erledigt** in den mitgelieferten Dateien oder ein ausdrücklicher **Status** in anderen
Layouts. Tracker-Importe und Erledigt-Markierungen je Übung erledigen keine Einheit.

In der letzten Planwoche öffnet **Plan abschließen** im Dashboard `Summary.md`
mit diesen Summen und Fragen. Die Antworten synchronisieren sich mit dem
Planrückblick in Strategie. Danach führt **Plan archivieren** zur Ablage; zuvor
versucht Sports erneut, den Rückblick zu synchronisieren. Konflikte, Sperren und
Übertragungsfehler stoppen das Verschieben. Bei schreibgeschützten Freigaben
bleibt der Rückblick in den archivierten Notizen. Das letzte erledigte Training
öffnet kein automatisches Popup.

## ODS-Importe

Beide Berechnungsgrade gibt es als ODS. Diese Downloads behalten ihr bisheriges
Layout, ihre Lastvorgaben und Technikpläne; die oben beschriebenen aktuellen
Änderungen gelten für XLSX. Beispiele im Plugin beginnen am nächsten Montag.
Sports importiert gespeicherte Werte und wertet keine Formeln aus. Berechne die
Datei in LibreOffice Calc neu und speichere sie vor dem Synchronisieren.
Für die Vorbereitung per Webseite/CLI verwendest du XLSX und wandelst das
fertige Ergebnis bei Bedarf in ODS um.
