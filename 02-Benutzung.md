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