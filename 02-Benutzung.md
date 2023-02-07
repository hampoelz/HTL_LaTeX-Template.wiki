> ℹ️ Eine ausführliche Dokumentation finden Sie im originalen [hampoelz/LaTeX-Template](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage) Repository, jedoch nur in englischer Sprache.

**Inhaltsverzeichnis**


# Projektordnerstruktur

```
LaTeX-Document/         
 +-- images/            # Platz für Ihre Bilder, Diagramme, etc.
 +-- out/               # Temporäre- und Protokoll-dateien
 |   +-- main.pdf       # Erstellte PDF wird auch im out-Ordner gespeichert
 +-- scripts/           
 +-- src/               # Zusätzliche tex-Dateien zB. für Abschnitte
 +-- styles/            
 |   +-- commands.sty   # Aktivieren/Deaktivieren vordefinierter Befehle und Umgebungen
 |   +-- custom.sty     # Platz für Ihre eigenen Stile
 |   +-- history.sty    # Style-Datei für den Git-Verlauf
 |   +-- htbla.sty      # Vorkonfigurierte Befehle für die HTL-Weiz
 |   +-- main.sty       # Konfigurationen, Aktivieren/Deaktivieren vordefinierter Pakete
 +-- main.tex           # Hauptdatei zum Schreiben des Dokuments
 +-- references.bib     # Datei für Bibtex-Referenzen, wenn aktiviert
```

# Erstellen des Dokuments

Das LaTeX-Dokument wird normalerweise durch Aufrufen des Befehls `Build LaTeX project` aus der Befehlspalette (<kbd>strg</kbd>+<kbd>shift</kbd>+<kbd>P</kbd>) oder aus dem `TeX` Badge (<kbd>strg</kbd>+<kbd>alt</kbd>+<kbd>X</kbd>) erstellt. Um das Dokument direkt zu kompilieren, können Sie auch den Ausführen-Button in VS Code oder die Tastenkombination <kbd>strg</kbd>+<kbd>alt</kbd>+<kbd>B</kbd> verwenden.

Der Status des aktuellen Builds wird durch eines der folgenden Abzeichen in der VS Code Statusleiste angezeigt:

- `🗸`: Das Dokument wurde erfolgreich erstellt
- `↻ Build`: Der Build wird ausgeführt
- `✗`: Der Build wurde mit einem Fehler beendet

Das aktuelle Build-Protokoll kann im `Ausgabe`-Tab (<kbd>strg</kbd>+<kbd>shift</kbd>+<kbd>U</kbd>) angezeigt werden, indem Sie `Latex Workshop` in der Dropdown-Liste auswählen. Alternativ wird das Protokoll auch in die Datei `out/main.log` geschrieben.

# Dokumentvorschau

Sie können die Vorschau Ihres Dokuments neben der Datei anzeigen, die Sie gerade bearbeiten. Sie können die Vorschau öffnen oder zwischen Ansichten wechseln, indem Sie den Befehl `View LaTeX PDF` aus der Befehlspalette (<kbd>strg</kbd>+<kbd>shift</kbd>+<kbd>P</kbd>) oder aus dem `TeX` Badge (<kbd>strg</kbd>+<kbd>alt</kbd>+<kbd>X</kbd>) aufrufen. Um direkt zu wechseln, können Sie auch den Vorschau-Button in VS Code oder das Tastenkürzel <kbd>strg</kbd>+<kbd>alt</kbd>+<kbd>V</kbd> im Editor verwenden.

Wenn Sie Ihr Dokument in einem separaten Fenster in der Vorschau anzeigen möchten, können Sie dies mit dem Browser tun, indem Sie den Befehl `View LaTeX PDF file in web browser` aufrufen.

Die Vorschau wird automatisch aktualisiert, sobald Sie Ihre `.tex` Datei speichern. (z.B. mit der Tastenkombination <kbd>strg</kbd>+<kbd>S</kbd>) Je nach Größe des Dokuments kann es einige Zeit dauern, bis Ihre Änderungen sichtbar werden, da das Dokument zunächst im Hintergrund kompiliert wird.

Im Vorschau-Viewer unterstützte Tastenkombinationen sind auf der folgenden Seite dokumentiert: https://github.com/mozilla/pdf.js/wiki/Frequently-Asked-Questions#faq-shortcuts

# Hovering- und Vorschaufunktionen

Sie können den Mauszeiger über einige LaTeX-Ausdrücke bewegen, um zusätzliche Informationen wie Paketdokumentation oder Zitatdetails anzuzeigen. Gleichungen und Referenzen können ebenfalls direkt in der Vorschau angezeigt werden.

Weitere Informationen zu Hover- und Vorschaufunktionen finden Sie unter: https://github.com/James-Yu/LaTeX-Workshop/wiki/Hover

# Dokumentensprache ändern

Sie können die Sprache des Dokuments sowie die Sprache der Rechtschreibprüfung ändern:

**Rechtschreibprüfungssprache:** Ändern Sie in der Datei `.vscode/settings.json` die Eigenschaft `cSpell.language` in Ihren [ISO 639-1](https://de.wikipedia.org/wiki/ISO_639-1)-Sprachcode:
```diff
diff -u .vscode/settings.json
@@ -3,4 +3,4 @@
  3     "git.pullTags": false,
  4     "git.mergeEditor": true,
- 5     "cSpell.language": "en",
+ 5     "cSpell.language": "de",
  6     "latex-workshop.latex.outDir": "%DIR%/out",
```
<br />

**Dokumentsprache:** Ändern Sie in der Datei `styles/main.sty` die Konfiguration `\usepackage[english]{babel}` auf Ihre Sprache:
```diff
diff -u styles/main.sty
@@ -26,7 +26,7 @@
  26 % ========================================
  27 %              Configurations             
  28 % ========================================
  29 
  30 % --------------- language ---------------
- 31 \usepackage[english]{babel}
+ 31 \usepackage[german]{babel}
  32 
```
<br />

Verwenden Sie in mehrsprachigen Dokumenten einfach eine Liste der erforderlichen Sprachen. Zum Beispiel `"cSpell.language": "en,de"` und `\usepackage[english,german]{babel}`