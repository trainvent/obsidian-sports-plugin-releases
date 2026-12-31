<img align="right" src="assets/LeLogo_white.svg" alt="Trainvent-Logo" width="64" height="64">

[Eigenen Trainingsplan im Browser erstellen](de/Trainingsplan-erstellen.md)

## Sports

<p><strong>Dein Training. Dein Fortschritt. Dein Obsidian-Vault.</strong></p>

<p>Plane in einer Tabelle. Erfasse deine Workouts. Mach jede Woche zählbar.</p>

<p>
  <a href="https://obsidian.md/">
    <img src="https://img.shields.io/badge/Obsidian-1.11.4%2B-7C3AED?style=flat-square&amp;logo=obsidian&amp;logoColor=white" alt="Obsidian 1.11.4 oder neuer">
  </a>
  <a href="https://github.com/trainvent/obsidian-sports-plugin-releases/releases/latest">
    <img src="https://img.shields.io/github/v/release/trainvent/obsidian-sports-plugin-releases?style=flat-square&amp;color=16A085&amp;label=release" alt="Neueste Version">
  </a>
</p>

<p>
  <a href="#installieren">Installieren</a> &nbsp;·&nbsp;
  <a href="#loslegen">Loslegen</a> &nbsp;·&nbsp;
  <a href="#anleitungen">Anleitungen</a> &nbsp;·&nbsp;
  <a href="#optionale-verbindungen">Verbindungen</a> &nbsp;·&nbsp;
  <a href="#hilfe-und-support">Hilfe</a> &nbsp;·&nbsp;
  <a href="README.md">English</a>
</p>

<p>Entwickelt von <a href="https://github.com/trainvent">Trainvent</a></p>

---

Sports verbindet deine **Trainingspläne, Workout-Ergebnisse, Kalender und Uhr-Aufzeichnungen**
in einem Obsidian-Dashboard, mit verknüpften Notizen für Ziele, Fortschritt
und wöchentliche Reflexion. Bring eine XLSX- oder ODS-Arbeitsmappe mit und mach sie zu deiner – von
Calisthenics und Street Workout bis Laufen, Schwimmen und anderen Sportarten.

Unter **Auswertung → Überblick** siehst du Wochenumfang und Sportanteile. Die **Heatmap**
zeigt pro Tag die Trainingsminuten als gestapelte Säule. Auf Zielseiten lassen sich vergleichbare erledigte Übungswerte
über sprachunabhängige Übungs-IDs verfolgen.

Sports behält seine gewählte Sprache, wenn sich die Sprache von Obsidian ändert.
Mit **An … anpassen** unter **Einstellungen → Sports → Quellen** passt du die
Sports-Oberfläche und Notizen bewusst an. Bestehende Vaults wählen dort nach diesem Update einmal ihre Sprache.
Katalog und Downloads folgen standardmäßig der Obsidian-Sprache. Unter
**Einstellungen → Sports → Erweitert → Sprache der Arbeitsmappe** kannst du eine andere Sprache wählen.

## Installieren

Sports ist im Verzeichnis der Community-Plugins von Obsidian verfügbar.

1. Öffne **Einstellungen → Community-Plugins → Durchsuchen**.
2. Suche nach **Sports**, wähle **Installieren** und dann **Aktivieren**.
3. Öffne **Einstellungen → Sports**, um Arbeitsmappe, Kalender oder Armbanduhr einzurichten.

Erfordert **Obsidian 1.11.4 oder neuer** auf dem Desktop. Mobilgeräte werden nicht unterstützt.
Die Garmin-Anbindung ist experimentell und nutzt inoffizielle Schnittstellen.

## Was du damit machen kannst

- **Planen:** Ziele, Trainingsteile, Wochenziele und datierte Einheiten verbinden.
- **Erfassen:** Sätze, Zeiten, Runden, Zusatzgewicht und andere Messwerte in deiner Arbeitsmappe eintragen.
- **Auswerten:** Pläne und Ergebnisse vergleichen, Trainingstrends verfolgen und Wochenrückblicke schreiben.
- **Quellen zusammenführen:** Einheiten aus der Arbeitsmappe, wiederkehrende Aktivitäten, Kalendertermine und Uhr-Aufzeichnungen (Garmin, Google Health, Trainingsdateien) gemeinsam sehen.
- **Notizen behalten:** normale Markdown-Dateien mit Platz für eigene Kommentare.
- In einer neuen [Sports-Base](de/Sports-verwenden.md#wochen-und-routinen-durchsuchen) kannst du die Wochen und Tage deines Programms oder das gesamte Journal ansehen.

Pläne und Ergebnisse fließen **Arbeitsmappe → Obsidian**: Du bearbeitest sie in deiner Tabelle und
schreibst Reflexionen in Obsidian. Wochenrückblicke und der abschließende Planrückblick synchronisieren sich
bei bearbeitbaren Nextcloud-Freigaben in beide Richtungen. Katalogpläne und beide manuellen Dateiformate enthalten beide Tabellen
im Blatt **Rückblick**. Ältere Dateien nutzen teilweise **Wochenrückblick** und **Strategie → Planrückblick**. Sports ändert nur die Rückblick-Zellen; Pläne und erfasste Ergebnisse bleiben in der Arbeitsmappe.
Diagramme werden lokal gezeichnet, ohne weiteres Community-Plugin oder Diagrammdienst.

## Loslegen

Wähle auf dem leeren Dashboard **Arbeitsmappe verbinden**. Sports öffnet die Einstellungen,
klappt **Arbeitsmappe** auf und setzt den Cursor ins Cloud-Link-Feld. Einrichtung und
spätere Änderungen nutzen dieselben Felder.

Für einen eigenen Plan öffne **Einstellungen → Sports → Quellen → Arbeitsmappe → Einrichtung**.
Wähle **Trainingsplan erstellen → Katalog öffnen**.
Der Katalog verarbeitet die Datei lokal im Browser. Folge der [Kurzanleitung](de/Trainingsplan-erstellen.md)
und fahre nach dem Erstellen des Tagebuchs bei Schritt 4 fort.

1. Wenn du direkt mit der vollständigen Vorlage arbeiten möchtest, wähle **Einrichtung → Manuell erstellen → Arbeitsmappen-Anleitung → Anleitung öffnen**. Lies
   [Arbeitsmappe.md](de/Arbeitsmappe.md), bevor du eine Datei anpasst; **Anleitung öffnen** zeigt sie auf
   [sports.trainvent.com/de/docs](https://sports.trainvent.com/de/docs/), **Herunterladen** speichert sie als Datei.
2. Lade unter **Manuell erstellen** die **Leere Vorlage** oder die **Beispiel-Arbeitsmappe** als XLSX oder ODS herunter.
3. Fülle die Datei mithilfe der Anleitung aus oder passe sie an deine Ziele, deine verfügbare Zeit, deine Ausrüstung
   und deine Sportarten an. Das kannst du selbst tun oder Datei und Anleitung
   deinem Chatbot geben. Lass **Erledigt** für künftige Einheiten frei.
4. Lade die fertige Datei zu Nextcloud oder einem anderen Dienst mit HTTPS-Download-Link hoch. Füge den Link unter
   **Cloud-Datei** ein; hat die Freigabe ein Passwort, trag es unter **Freigabe-Passwort** ein. Lass die
   Blattzuordnungen unter **Blätter** und **Zeitplan** auf **Strategie**, **Trainingstagebuch**,
   **Wochenrückblick** und **Wochenplan**. Sports erkennt **Rückblick** in aktuellen Dateien automatisch. **Wochenplan** ist optional.
5. Wähle das Synchronisieren-Symbol oben unter **Quellen** und dann in der Befehlspalette oder der Seitenleiste
   **Sports: Dashboard öffnen**.
6. Erfasse Training in der Arbeitsmappe, berechne neu und speichere, falls sie Formeln verwendet,
   und synchronisiere erneut.
7. **Optional: Nutze [Calcrow](https://calcrow.com/) für alltägliche Änderungen im Blatt Trainingstagebuch.**
   Calcrow stammt von Trainvent. Speichere Änderungen in der Cloud-Arbeitsmappe, bevor du Sports synchronisierst.

## Training im Dashboard anzeigen

Für das heutige Training, anstehende Einheiten und Links zu Diese Woche, Überblick und Protokoll:

````markdown
```sports-dashboard
```
````

Nur das heutige Training:

````markdown
```sports-today
```
````

Beide funktionieren in der Leseansicht und in Live Preview. Wähle ein Datum, um seine Tagesnotiz zu öffnen,
auch an Tagen ohne Training. Siehe [Einbettungsoptionen](de/Sports-verwenden.md#training-in-eine-andere-notiz-einbetten).

## Anleitungen

| Anleitung | Wofür |
| --- | --- |
| [Arbeitsmappe](de/Arbeitsmappe.md) | Vorlage ausfüllen, Ziele und Blätter festlegen, Bewertung einrichten, Plan prüfen |
| [Erfassung](de/Erfassung.md) | Workouts erfassen, Erledigt-Status und Gewichte, eigene Trainingstagebuch-Layouts |
| [Sports verwenden](de/Sports-verwenden.md) | Notizen, Diagramme, Kalender und Uhren verbinden, Pläne abschließen oder wiederherstellen |
| [Fehlerbehebung](de/Fehlerbehebung.md) | Cloud-Links, Synchronisierungszeitpunkte, fehlende Daten, Notizkonflikte und Wiederherstellung |

Die Anleitungen stehen auch auf [sports.trainvent.com/de/docs](https://sports.trainvent.com/de/docs/). Öffne die
Arbeitsmappen-Anleitung in den Einstellungen oder jede Anleitung über die Befehlspalette. Anleitungsnotizen aus früheren
Versionen bleiben als deine eigenen Notizen im Vault; Sports aktualisiert sie nicht mehr.

| Ausgangspunkt | XLSX | ODS |
| --- | --- | --- |
| Leere Vorlage | [XLSX](templates/Training-Vorlage.xlsx) | [ODS](templates/Training-Vorlage.ods) |
| Beispielplan | [XLSX](templates/Training-Beispiel.xlsx) | [ODS](templates/Training-Beispiel.ods) |

Diese Dateien enthalten **Trainingstagebuch**, **Berechnungen** und **Rückblick**. Das Beispiel umfasst 48 Einheiten in zwölf Wochen und 30 Übungen. Alle Einheiten sind offen. Probiere den [zweiminütigen Rechentest](de/Arbeitsmappe.md#das-beispiel-in-zwei-minuten-prüfen) an einer Kopie aus. Über das Zahnrad neben **Leere Vorlage** in Sports kannst du den **Wochenplan** hinzufügen. Für ein Tagebuch mit flexibler Größe starte mit der [Katalogvorlage](de/Trainingsplan-erstellen.md).

Die hier verlinkten Dateien verwenden Kilogramm. Für Pfund erstelle in Sports
eine XLSX und wähle **Pfund (lb)**.

## Optionale Verbindungen

- **Garmin:** Verbinde dich unter **Quellen → Armbanduhr → Garmin**, um aufgezeichnete Aktivitäten zu importieren. Das funktioniert
  auch ohne Arbeitsmappe. Einrichtung, gespeicherte Daten und die experimentelle Coach-Option beschreibt
  [Garmin-Aktivitäten synchronisieren](de/Sports-verwenden.md#garmin-aktivitäten-synchronisieren).
- **Google Health (Fitbit, Pixel Watch):** Verbinde dich unter **Quellen → Armbanduhr → Google Health** mit deinem Google-Konto. Siehe
  [Google-Health-Aktivitäten synchronisieren](de/Sports-verwenden.md#google-health-aktivitäten-synchronisieren).
- **Apple Watch und andere Uhren:** Speichere Trainings als FIT-, TCX- oder GPX-Dateien in einem freigegebenen Cloud-Ordner,
  zum Beispiel mit HealthFit und Dropbox, und füge seinen Link unter **Quellen → Armbanduhr → Apple Watch und andere** in **Cloud-Ordner** ein. Siehe [Trainingsdateien](de/Sports-verwenden.md#trainingsdateien-apple-watch-und-andere-uhren).
- **Kalender:** Wähle unter **Quellen → Zeitplan** den **ICS-Kalender** für einen Trainings-Feed aus Google Calendar,
  Nextcloud oder einer anderen ICS-Quelle. Siehe [Zeitpläne und Kalender](de/Sports-verwenden.md#zeitpläne-und-kalender).

## Einen Plan abschließen

Wähle in der letzten Planwoche **Plan abschließen** im Dashboard-Kalender. Prüfe in
`Zusammenfassung.md` die Wochenrückblicke und die Häkchen unter **Reflektiert**.
Beantworte die sechs Fragen und wähle unten **Plan archivieren** und den Zielordner.
Sports synchronisiert den Planrückblick erneut, bevor es die Notizen gemeinsam verschiebt.
Eine Sperre oder ein Übertragungsfehler stoppt den Vorgang. Bei schreibgeschützten
Freigaben bleiben deine Antworten in den Notizen. Wurden beide Fassungen geändert, fragt Sports vor dem
Archivieren, welche Antworten du behalten möchtest.

## Aktuelle Grenzen

- Nur Desktop, mit einem aktiven Plan aus einer Arbeitsmappe. Schließe den aktuellen Plan ab, bevor du einen anderen beginnst oder wiederherstellst.
- In die Arbeitsmappe schreibt Sports Wochenrückblicke und Antworten zum Planrückblick, und nur bei bearbeitbaren Nextcloud-Freigaben.
- Kein Hochladen von Workouts auf die Uhr, kein Zurückschreiben in den Kalender und kein automatisches Coaching.
- Blattnamen sind einstellbar; beliebige Spaltenzuordnung und eine Importvorschau gibt es nicht.
- Wiederkehrende Aktivitäten folgen einem Wochenplan; Änderungen einzelner Vorkommen und Zeitzonenumrechnung des Zeitplans sind nicht umgesetzt.
- Erledigte Einheiten und ihre verknüpften Trainingsvorgaben sind geschützt. Entfernte erledigte Einheiten bleiben zwischengespeichert; entfernte unerledigte Zeilen verlassen den aktiven Plan.
- Konflikte in erstellten Notizen müssen manuell gelöst werden; eine Oberfläche dafür gibt es nicht.

## Datenschutz

Externe Anfragen beginnen erst, wenn du eine Cloud-Datei einrichtest, einen ICS-Kalender
mit Abonnementlink wählst, einen Cloud-Ordner einträgst oder Garmin bzw. Google Health verbindest. Google-Health-Daten werden über Googles
Health API (`health.googleapis.com`) mit reinem Lesezugriff auf Aktivitäts- und Fitnessdaten abgerufen. Die Synchronisierung des Cloud-Ordners lädt nur die eingestellte HTTPS-Quelle herunter und lädt nie etwas hoch
oder ändert sie. Die Cloud-Datei wird heruntergeladen; erlaubt ihre Nextcloud-Freigabe Bearbeiten, lädt Sports sie
mit nur geänderten Wochenrückblick-Zellen oder Antworten zum Planrückblick wieder hoch. Ein Freigabe-Passwort liegt im Geheimnisspeicher von Obsidian. Freigabelinks werden in den Plugin-Einstellungen gespeichert und können jedem Zugriff geben,
der sie kennt. Die Vorlage wird als Browser-Download angeboten;
das Plugin liest und schreibt keine Dateien außerhalb des Vaults.

Importierte Trainingsdaten, Synchronisierungseinstellungen und die Grundlagen der erstellten Abschnitte werden
in den Plugin-Einstellungen im Vault gespeichert. Sie können mit deinem Vault-Synchronisierungsdienst übertragen werden.
Erstellte Notizen und Anleitungen werden über die Vault-Schnittstelle von Obsidian geschrieben.
Fehlt eine Notiz, prüft Sports die zwischengespeicherten Eigenschaften im eingestellten
Notizordner und in den üblichen Sports-Unterordnern. Solange eine Notiz fehlt, prüft Sports
auch die aktive Notiz und Notizen, die du öffnest. Nur wenn `sports_folder`, `sports_id`
und `sports_uid` übereinstimmen, ordnet Sports die Notiz wieder zu. Für diese Suche
liest Sports keine Notizinhalte und listet den Vault nicht vollständig auf.
Sports liest und beschreibt die Zwischenablage nicht.
Die Dateien `settings.md` abgeschlossener Pläne behalten Link zur Arbeitsmappe, importierten Plan und
Grundlagen der erstellten Abschnitte im Archivordner. Sicherungskopien behalten den vollständigen
Notizinhalt im versteckten Plugin-Speicher. Diese Dateien können mit Vault-Synchronisierung
oder Sicherungen übertragen werden; entferne private Links und Trainingsdaten, bevor du sie teilst.
Garmin- und Google-Health-Token liegen im geschützten Speicher von Obsidian; Zugangsdaten werden nie gespeichert.
Siehe die vollständige [Datenschutzerklärung](https://sports.trainvent.com/de/privacy/) und die [Sports-Website](https://sports.trainvent.com/de/). Es werden keine
Nutzungsdaten erhoben. **Einstellungen → Kontakt** enthält einen Link zu [GitHub Sponsors](https://github.com/sponsors/leonmarq); andere Werbung gibt es nicht.

## Lizenz und Hinweise

Basiert auf dem [Obsidian sample plugin](https://github.com/obsidianmd/obsidian-sample-plugin).
Der ursprüngliche Urheberrechtshinweis und die Lizenz 0-BSD stehen in [LICENSE](LICENSE).
Lizenzen und Hinweise zu mitgelieferten Abhängigkeiten stehen in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md)
und im ausgelieferten `main.js`, darunter fflate, read-excel-file mit seinem auf saxen basierenden
Parser, worker-f, garminconnect-js und ical.js.

## Hilfe und Support

[Melde ein Problem](https://github.com/trainvent/obsidian-sports-plugin-releases/issues) mit
deiner Obsidian- und Sports-Version, der Fehlermeldung und den Schritten zum Nachstellen. Entferne
private Freigabelinks, Zugangsdaten und persönliche Trainingsdaten aus Anhängen.
Du kannst dich auch an den [Trainvent-Support](https://next.trainvent.com/de/software-support/?app=obsidian-sports) wenden
oder die [Entwicklung unterstützen](https://github.com/sponsors/leonmarq).
