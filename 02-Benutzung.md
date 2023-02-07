_Eine ausführliche Dokumentation finden Sie im originalen [hampoelz/LaTeX-Template](https://github.com/hampoelz/LaTeX-Template/wiki/02-Usage) Repository, jedoch nur in englischer Sprache._

**Inhaltsverzeichnis**

* [Projektordnerstruktur](02-Benutzung#projektordnerstruktur)
* [Erstellen des Dokuments](02-Benutzung#erstellen-des-dokuments)
* [Dokumentvorschau](02-Benutzung#dokumentvorschau)
* [Hovering- und Vorschaufunktionen](02-Benutzung#hovering--und-vorschaufunktionen)
* [Dokumentensprache ändern](02-Benutzung#dokumentensprache-%C3%A4ndern)
* [Vorkonfigurierte Befehle und Umgebungen](02-Benutzung#vorkonfigurierte-befehle-und-umgebungen)
  * [Titel mit HTL-Weiz Logo](02-Benutzung#titel-mit-htl-weiz-logo)
  * [HTL-Weiz Kopfzeile](02-Benutzung#htl-weiz-kopfzeile)
  * [Benutzerdefinierte Textgröße](02-Benutzung#benutzerdefinierte-textgr%C3%B6%C3%9Fe)
  * [Zentrierter Titel mit Inhaltsverzeichnis](02-Benutzung#zentrierter-titel-mit-inhaltsverzeichnis)
  * [Hervorheben von Text](02-Benutzung#hervorheben-von-text)
  * [Spalten mit benutzerdefinierter Breite ausrichten](02-Benutzung#spalten-mit-benutzerdefinierter-breite-ausrichten)
  * [Betitelte Umgebung](02-Benutzung#betitelte-umgebung)
  * [Box mit verbleibender Seitengröße](02-Benutzung#box-mit-verbleibender-seitengr%C3%B6%C3%9Fe)
  * [Grauer Kasten](02-Benutzung#grauer-kasten)
* [Vorkonfigurierte Skripte/Tasks](02-Benutzung#vorkonfigurierte-skriptetasks)
* [Empfohlene und vorkonfigurierte Pakete](02-Benutzung#empfohlene-und-vorkonfigurierte-pakete)
  * [Literaturverwaltung](02-Benutzung#literaturverwaltung)
  * [Code mit Syntaxhervorhebung einfügen](02-Benutzung#code-mit-syntaxhervorhebung-einf%C3%BCgen)
  * [Markdown einfügen](02-Benutzung#markdown-einf%C3%BCgen)
* [Aktualisieren](02-Benutzung#aktualisieren)
* [Git Versionsverlauf](02-Benutzung#git-versionsverlauf)
* [Automatische Veröffentlichung des Dokuments](02-Benutzung#automatische-ver%C3%B6ffentlichung-des-dokuments)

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

# Vorkonfigurierte Befehle und Umgebungen

Die Vorlage enthält einige vorkonfigurierte LaTeX-Befehle und -Umgebungen, um gängige Szenarien zu vereinfachen. Einige weniger häufige sind standardmäßig nicht aktiviert. Um diese zu aktivieren, müssen Sie diese in der Datei `styles/commands.sty` auskommentieren. Verfügbare Befehle und Umgebungen sind zusammen mit der dazugehörigen Dokumentation unten aufgeführt:

## Titel mit HTL-Weiz Logo

Fügen Sie den Titel mit dem HTL-Weiz Logo ein.

- **Standardmäßig aktiviert:** Ja
- **Erforderliche Pakete:** keine
- **Verwendung:** `\htltitle{<Title>}`

## HTL-Weiz Kopfzeile

Verwenden Sie eine Kopfzeile mit dem Logo der HTL Weiz, einem Titel und etwas Inhalt _(z.B. einer Beschreibung)_.

- **Standardmäßig aktiviert:** Ja
- **Erforderliche Pakete:** `fancyhdr`, `calc`
- **Verwendung:** `\htlheader{<Titel>}{<Inhalt>}`

## Benutzerdefinierte Textgröße

Ändern Sie die Textgröße.

- **Standardmäßig aktiviert:** Ja
- **Erforderliche Pakete:** keine
- **Verwendung:** `\tsize<Größe>{<Text>}`

Verfügbare Textgrößen: `tiny`, `script`, `footnote`, `small`, `normal`, `large`, `Large`, `LARGE`, `huge`, `Huge`

Daraus ergeben sich folgende Befehlskombinationen:

- `\tsizetiny{<Text>}`
- `\tsizescript{<Text>}`
- `\tsizefootnote{<Text>}`
- `\tsizesmall{<Text>}`
- `\tsizenormal{<Text>}`
- `\tsizelarge{<Text>}`
- `\tsizeLarge{<Text>}`
- `\tsizeLARGE{<Text>}`
- `\tsizehuge{<Text>}`
- `\tsizeHuge{<Text>}`

## Zentrierter Titel mit Inhaltsverzeichnis

Fügen Sie einen Titel, sowie ein Inhaltsverzeichnis ein und zentrieren Sie beides vertikal auf der Seite mit einem leichten Versatz.

- **Standardmäßig aktiviert:** Nein
- **Erforderliche Pakete:** keine
- **Verwendung:** `\maketitletoc`

## Hervorheben von Text

Hinterlegen Sie Text mit einer gelben Farbe.

- **Standardmäßig aktiviert:** Ja
- **Benötigte Pakete:** `xcolor`
- **Verwendung:** `\hl{<Text>}`

## Spalten mit benutzerdefinierter Breite ausrichten

Fügen Sie rechtsbündige, zentrierte und linksbündige Tabellenspalten mit benutzerdefinierten Breiten hinzu.

- **Standardmäßig aktiviert:** Ja
- **Erforderliche Pakete:** `array`
- **Verwendung**:
  ```latex
  \begin{tabular}{ L{<width>} C{<width>} R{<width>} }
    ...
  \end{tabular}
  ```

Verfügbare Spaltentypen:

- `L{<width>}` _(linksbündige Spalte mit benutzerdefinierter Breite)_
- `C{<width>}` _(mittig ausgerichtete Spalte mit benutzerdefinierter Breite)_
- `R{<width>}` _(rechtsbündige Spalte mit benutzerdefinierter Breite)_

### Betitelte Umgebung

Rücken Sie den Inhalt der Umgebung um die Länge eines bestimmten Titels ein.

- **Standardmäßig aktiviert:** Nein
- **Benötigte Pakete:** `enumitem`
- **Verwendung**:
  ```latex
  \begin{titled}{<Title>}
    ...
  \end{titled}
  ```
- **Beispiel**:
  ```latex
  \begin{titled}{lorem ipsum: }
    Lorem ipsum\\
    Lorem ipsum\\
    ...
  \end{titled}
  ```

Ausgabe des Beispiels:
```
lorem ipsum: Lorem ipsum  
             Lorem ipsum  
             ...  
```

## Box mit verbleibender Seitengröße

Erstellen Sie eine neue Box-Umgebung, in der Sie den Befehl `\restspace` verwenden können. Wobei `\restspace` durch den verbleibenden vertikalen Platz ersetzt wird, der auf der aktuellen Seite verfügbar ist.

- **Standardmäßig aktiviert:** Nein
- **Benötigte Pakete:** `tcolorbox`
- **Verwendung**:
  ```latex
  \begin{restofpage}[<options>]
    ...
  \end{restofpage}
  ```
- **Beispiel**:
  ```latex
  \begin{restofpage}[frame style, boxrule=0.5pt]
    \includegraphics[height=\restspace]{images/lorem_picsum.jpg}
  \end{restofpage}
  ```

## Grauer Kasten

Erstellen Sie eine einfache graue Box mit Text für ein paar Anmerkungen.

- **Standardmäßig aktiviert:** Nein
- **Benötigte Pakete:** `tcolorbox`
- **Verwendung:** `\graybox{<Text>}`

# Vorkonfigurierte Skripte/Tasks

Es gibt einige vorkonfigurierte Tasks in VS Code. Sie können Tasks über "Gehe zu Datei ..." (<kbd>strg</kbd>+<kbd>P</kbd>) ausführen, indem Sie `task`, Leerzeichen und den Befehlsnamen eingeben. Zum Beispiel `task update template`.

Die folgenden VS Code Tasks sind verfügbar:

- `clean`: Entfernen Sie alle temporären Dateien
- `update template`: Ziehen Sie Vorlagenänderungen in Ihr Dokument
- `check template updates`: Überprüfen Sie, ob die Vorlage neue Änderungen enthält
- `install requirements`: Installieren und konfigurieren Sie alle erforderliche Software (nur Windows)

# Empfohlene und vorkonfigurierte Pakete

Einige nützliche Pakete können in der Datei `styles/main.sty` im Abschnitt "Enable or disable packages" aktiviert werden. Um ein Paket zu aktivieren, kommentieren Sie die entsprechende Zeile aus. In manchen Fällen müssen mehrere Zeilen auskommentiert werden. Verwandte Zeilen sind mit `|` gekennzeichnet.

## Literaturverwaltung

Um die Bibliographieverwaltung mit bibtex zu aktivieren, müssen Sie den Abschnitt "bibliography management" in der Datei `styles/main.sty` auskommentieren:

```latex
% ------- bibliography management --------
\usepackage[                            % ┝ easier and more flexible bibliography management
 backend=biber,                         % |
 style=iso-numeric,                     % | or iso-authoryear
]{biblatex}                             % |
\addbibresource{references.bib}         % |
```

Jetzt können Sie Ihre Quellen zur Datei `references.bib` hinzufügen. Die Datei enthält bereits Beispiele, wie man ein Buch oder einen Wikipedia-Artikel als Quelle hinzufügt.

Um Ihnen den Einstieg zu erleichtern, sind hier ein paar nützliche Bibtex-Befehle aufgelistet:

- `\cite{<cite_key>}`: Fügen Sie einen Verweis auf die angegebene Quelle ein. Dabei ist `<cite_key>` der Name Ihrer Quelle, den Sie in der Datei `references.bib` angegeben haben.
- `\cite[<Seite>]{<cite_key>}`: Fügen Sie einen Verweis auf die angegebene Quelle ein und verweisen Sie auf eine bestimmte Seite.
- `\printbibliography`: Erstellen Sie ein Literaturverzeichnis der Quellen, auf die Sie sich beziehen.
- `\nocite{*}`: Nehmen Sie beim Erstellen des Literaturverzeichnisses alle Einträge aus der Datenbank auf, unabhängig davon, ob sie referenziert sind oder nicht.

Nützliche Links:
- Bibtex-Wiki: https://en.wikibooks.org/wiki/LaTeX/Bibliography_Management#BibTeX
- Verwendung von Bibtex: http://mirrors.ctan.org/biblio/bibtex/base/btxdoc.pdf

## Code mit Syntaxhervorhebung einfügen

Um die Code-Hervorhebung mit dem minted Paket zu aktivieren, müssen Sie den Abschnitt "source code formatting" in der Datei `styles/main.sty` auskommentieren:

```latex
% -------- source code formatting --------
\PassOptionsToPackage{outputdir=\auxDir}{minted}\usepackage{minted}
```

Jetzt können Sie mit der `minted` Umgebung einen Code mit Syntaxhervorhebung hinzufügen:

```latex
\begin{minted}[<Syntax>]
  ...
\end{minted}
```

Um beispielsweise Python-Quellcode hervorzuheben, können Sie die Umgebung wie folgt verwenden:

```latex
\begin{minted}[python]
  for x in "banana":
    print(x)
\end{minted}
```

Um Quellcode aus einer Datei zu importieren, können Sie `\inputminted{<Syntax>}{<Datei>}` verwenden.

> ℹ️ Information
>
> Das minted Paket verwendet das Pygments Python-Modul zur Syntaxhervorhebung.
> Daher muss Python auf Ihrem System installiert sein. Sie können es von der [Python-Website](https://www.python.org/downloads/) herunterladen oder den Paketmanager Ihres Betriebssystems verwenden.
>
> Manche Python-Distributionen enthalten Pygments nicht _(siehe einige der Optionen unter "Alternative Implementations" auf der Python-Site)_. Daher müssen Sie Pygments möglicherweise manuell mit pip installieren: `pip install Pygments`.

## Markdown einfügen

Um die Markdown-Unterstützung zu aktivieren, müssen Sie die Zeile "markdown support" des Abschnitts "markdown support" in der Datei `styles/main.sty` entfernen:

```latex
% ----------- markdown support -----------

    % ::::::: configuration ::::::::
    % \PassOptionsToPackage{smartEllipses}{markdown}                  % enable ellipses
    % \PassOptionsToPackage{hashEnumerators}{markdown}                % enable additional list declarations
    % \PassOptionsToPackage{pipeTables,tableCaptions}{markdown}       % enable tables
    % \PassOptionsToPackage{fencedCode}{markdown}                     % enable inline code-blocks
    % \PassOptionsToPackage{inlineFootnotes}{markdown}                % enable inline footnotes
    % \PassOptionsToPackage{hybrid}{markdown}                         % enable LaTeX in markdown
    %::::::::::::::::::::::::::::::

\usepackage{markdown}\def\markdownOptionOutputDir{\auxDir}          % markdown support
```

Die Markdown-Integration bietet einige Konfigurationsoptionen, um Unterstützung für Tabellen, Fußnoten und mehr hinzuzufügen. Je nach Anforderung können die Zeilen im Abschnitt "markdown support" unter "configuration" zur Konfiguration auskommentiert werden.

Jetzt können Sie Teile Ihres LaTeX-Dokuments mit der Markupsprache Markdown schreiben:

```latex
\begin{markdown}
  ...
\end{markdown}
```

Um externe Markdown-Dateien einzubinden, können Sie `\markdownInput{<Datei>}` verwenden.

# Aktualisieren

Wenn neue Änderungen in das Vorlagen-Repository übertragen werden, können Sie Ihr Dokument mit dem integrierten Aktualisierungsskript aktualisieren, um die Änderungen einfach auf Ihr Dokument anzuwenden.

Das Öffnen eines Dokuments mit VS Code öffnet ein neues Konsolenfenster, welches automatisch den `check template updates` Task ausführt und Sie über neue Updates benachrichtigt.

Abschließend muss zum Aktualisieren der Task `update template` ausgeführt werden (z.B. über "Gehe zu Datei ..." (<kbd>strg</kbd>+<kbd>P</kbd>), indem Sie `task update template` eingeben). Sie können nun zwischen den beiden Optionen `run or continue` und `abort` wählen:

- `run or continue`: Starten Sie den Update-Vorgang oder fahren Sie fort, nachdem das Update zu Konflikten geführt hat.
- `abort`: Brechen Sie den Aktualisierungsvorgang ab und stellen Sie den Zustand vor der Aktualisierung wieder her. Kann nur ausgeführt werden, nachdem das Update zu Konflikten geführt hat.

**Aktualisierungskonflikte**

Wenn es Konflikte gibt, die nicht automatisch gelöst werden können, fordert das Aktualisierungsskript dazu auf, die Konflikte manuell zu lösen.

Konflikte können über Git-Befehlszeilentools oder über den VS Code Zusammenführungseditor _(Merge-Editor)_ gelöst werden.

In Konflikt stehende Dateien werden in der Versionskontrollansicht (<kbd>strg</kbd>+<kbd>shift</kbd>+<kbd>G</kbd> <kbd>G</kbd>) unter dem Abschnitt "Änderungen zusammenführen" aufgelistet. Ein Klick auf einen Eintrag öffnet den Merge-Editor. Nachdem die Konflikte gelöst wurden, kann die Zusammenführung im Editor mit dem "Zusammenführen abschließen"-Button akzeptiert werden, oder die Änderungen werden in der Versionskontrollansicht gestaged.

Um das Update abzuschließen, muss der Task `update template` erneut mit der Option `run or continue` ausgeführt werden.

Nützliche Links:
- VS Code Quellcodeverwaltung: https://code.visualstudio.com/docs/sourcecontrol/overview
- VS Code Zusammenführungseditor: https://code.visualstudio.com/updates/v1_69#_3-way-merge-editor
- Git Mergetool: https://git-scm.com/docs/git-mergetool

# Git Versionsverlauf

Die Vorlage enthält eine vorkonfigurierte Zeitleiste und eine Tabelle, die den Git-Änderungsverlauf des Projekts innerhalb des Dokuments visualisieren können.

Wenn Ihr Dokument in ein öffentlich zugängliches GitHub-Repository hochgeladen wird, werden die visualisierten Commits automatisch mit dem GitHub-Repo verknüpft und das Profilbild des Committers angezeigt.

Sie können die Zeitleiste oder die Tabelle mit den folgenden LaTeX-Befehlen einbinden:

- Zeitleiste: `\IncludeHistoryTimeline`
- Tabelle: `\IncludeHistoryTable`

Die Konfigurationen finden Sie in der Datei `main.sty`. Sie können den Titel der generierten Zeitleiste ändern, die maximale Anzahl der in der Historie anzuzeigenden Commits festlegen und die zu ignorierenden Commits angeben.

Beispiel für die Zeitachse und Tabelle des Git-Änderungsverlaufs:

<img src="https://user-images.githubusercontent.com/28979769/185455755-6f28a102-b14a-40e9-a774-b19faf260cb1.png" alt="timeline" width="600" />

<img src="https://user-images.githubusercontent.com/28979769/185666600-d7de15ac-d80f-48d8-8345-83ec0f1bc8d7.png" alt="table" width="600" />

# Automatische Veröffentlichung des Dokuments

Diese Vorlage enthält einen vorkonfigurierten GitHub-Workflow, der Ihr Dokument erstellt und veröffentlicht, wenn sich das Dokument in einem Branch mit dem Namen `main` befindet. Standardmäßig ist der Veröffentlichungs-Teil deaktiviert.

Um diesen zu aktivieren, verwenden Sie git, um einn neuen Tag mit dem Namen `build` zu erstellen.

Wenn Sie mit der Git-CLI nicht vertraut sind, können Sie auch ein neues Release in Ihrem Github-Repository erstellen und es mit `build` taggen.