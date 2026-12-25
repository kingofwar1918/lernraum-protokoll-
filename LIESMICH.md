# Lernraum-Protokoll – Einrichtung

## 1. Einmalig: App online stellen (Lehrperson)

iPads führen lokale HTML-Dateien nicht als App aus. Deshalb braucht die App eine Webadresse.
Der Server liefert nur die leere App aus. **Die Einträge der Lernenden bleiben auf dem iPad und werden nie übertragen.**

Mit GitHub Pages:
1. Neues Repository anlegen, z. B. `lernraum`.
2. Alle Dateien aus diesem Ordner **direkt ins Hauptverzeichnis** hochladen (`index.html` darf nicht in einem Unterordner liegen).
3. Settings → Pages → Branch `main`, Ordner `/ (root)` → Save.
4. Nach 1–2 Minuten ist die App erreichbar, z. B. `https://BENUTZERNAME.github.io/lernraum/`.

Jeder andere Webspace mit https funktioniert ebenso (z. B. Schulwebserver).

**Wichtig:** Die Adresse danach nie mehr ändern. Einträge sind an die Adresse gebunden.

Vor dem Einsatz in `index.html` den PIN ändern (ganz oben im Block `DATEN`, Zeile `lehrerPin`).

## 2. Lernende einrichten (einmal pro iPad)

1. Adresse in **Safari** öffnen (z. B. per QR-Code).
2. Teilen-Symbol → «Zum Home-Bildschirm» → «Hinzufügen».
3. Safari schliessen, «Lernraum» auf dem Home-Bildschirm öffnen, Name und Klasse eintragen.

Ab dann immer das Symbol auf dem Home-Bildschirm benutzen. Die App funktioniert auch ohne Internet.

## 3. Ablauf für Lernende

1. **Plan:** Easy Mode (Satzanfänge, Beispiele) oder Hard Mode (gleiche Fragen ohne Hilfe) wählen. Ziel, Wieso und geschätzte Minuten eintragen.
2. **Planung anpassen** (freiwillig, am selben Tag, bis die Reflexion abgeschlossen ist): Der erste Plan bleibt stehen, die Anpassung erscheint blau mit Uhrzeit und Begründung.
3. **Reflexion:** gebrauchte Minuten, Ziel erreicht?, Gründe antippen und in einem eigenen Satz erklären, Vorsatz.
4. **Schlussseite:** alles nochmals lesen, Selbstkontrolle, abschliessen. Danach ist der Eintrag gesperrt und die Übersicht erscheint.
5. **Abgabe:** «Word-Datei erstellen» und die Datei über Teams, OneDrive oder Mail abgeben.

Texte, Satzanfänge, Gründe und Checkliste stehen oben in `index.html` im Block `DATEN`.

## 4. Für Lehrpersonen

- **Einfach lesen:** Word-Datei öffnen. Mehr braucht es nicht.
- **Direktlink:** Adresse mit `?ansicht=lehrer` am Schluss öffnet gleich den Bereich für die Lehrperson.
- **Prüfen und Klassenübersicht:** App öffnen → «Für die Lehrperson» → PIN → Word-Dateien hineinziehen.
  Die App zeigt, ob im Word nachträglich Text verändert wurde, und stellt die Originaleinträge dar.
- **Einträge verloren** (neues iPad, App gelöscht): Auf dem iPad der Lernenden «Für die Lehrperson» → «Dieses Gerät» → «Word-Datei einlesen».

## Änderungen an der App

`index.html` im Repository ersetzen. Die iPads übernehmen die neue Version spätestens beim zweiten Öffnen; die Einträge bleiben erhalten.
