**Unterstützte Betriebssysteme:**
- [x] [Windows](#windows)
  - [Automatische Einrichtung](#automatische-einrichtung-windows)
  - [Manuelle Einrichtung](#manuelle-einrichtung-windows)
- [x] [Linux](#linux)
  - [Manuelle Einrichtung](#manuelle-einrichtung-linux)

# Windows

## Automatische Einrichtung (Windows)

Dieses Projekt enthält ein Skript, das beim ersten Start die gesamte erforderliche Software installiert und konfiguriert sowie Ihr Dokument basierend auf dieser Vorlage erstellt.

Das Skript kann mehrere Male ausgeführt werden, um weitere Dokumente einzurichten.

1. Navigieren Sie zu dem Ordner, in dem Sie ein neues Dokument erstellen möchten.
2. Kopieren Sie den folgenden Befehl, fügen Sie ihn in die Adressleiste des Datei-Explorers oder in eine Eingabeaufforderung ein und drücken Sie die <kbd>Enter</kbd> Taste:

```ps
cmd /c curl -s https://raw.githubusercontent.com/hampoelz/HTL_LaTeX-Template/main/scripts/install.bat -o LaTeXDocument.bat && .\LaTeXDocument.bat
```

> ℹ️ Hinweis
>
> Um das Dokument umzubenennen, ersetzen Sie `LaTeXDocument` in dem Befehl durch den gewünschten Namen.

Im Abschnitt [Benutzung](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung) erfahren Sie mehr über die Verwendung dieser Vorlage.

## Manuelle Einrichtung (Windows)

**Erforderliche Software**:

- [git](https://gitforwindows.org/)
- [vs-code](https://code.visualstudio.com/)
- [perl](https://www.perl.org/) _(zum Beispiel [strawberry-perl](https://strawberryperl.com/))_
- eine TeX-Distribution _(zum Beispiel [miktex](https://miktex.org/) oder [texlive](https://www.tug.org/texlive/))_
- [latexmk](https://ctan.org/pkg/latexmk/)
- [luatex](https://ctan.org/pkg/luatex)

Nachdem Sie alles installiert haben, erstellen Sie Ihr Dokument mit dieser Vorlage:

1. Als Erstes müssen Sie einen neuen Ordner erstellen, in den das Dokument gespeichert werden soll
2. Initialisieren Sie ein neues Git-Repository in diesem Ordner mit dem Befehl `git init`
3. Führen Sie den folgenden Befehl aus:

```ps
curl -s https://raw.githubusercontent.com/hampoelz/HTL_LaTeX-Template/main/scripts/update.bat -o ..\update.bat && ..\update.bat && del ..\update.bat
```

Öffnen Sie den Ordner mit VS Code und Sie können mit dem Schreiben loslegen.

Im Abschnitt [Benutzung](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Benutzung) erfahren Sie mehr über die Verwendung dieser Vorlage.

# Linux

## Manuelle Einrichtung (Linux)