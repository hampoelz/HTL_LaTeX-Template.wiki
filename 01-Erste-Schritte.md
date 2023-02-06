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

Im Abschnitt [Verwendung](https://github.com/hampoelz/HTL_LaTeX-Template/wiki/02-Verwendung) erfahren Sie mehr über die Verwendung dieser Vorlage.

## Manuelle Einrichtung (Windows)

# Linux

## Manuelle Einrichtung (Linux)