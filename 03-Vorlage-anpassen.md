# Einführung

Sie können auf der Grundlage dieses Projekts Ihre eigene LaTeX-Vorlage erstellen, alles anpassen und eigene Funktionen hinzufügen und dann Ihre Dokumente darauf aufbauen, als ob Sie dieses Projekt als Vorlage verwenden würden. Ihr Dokument wird dann basierend auf der von Ihnen erstellten Vorlage aktualisiert, und Sie können Ihre Vorlage basierend auf dieser Vorlage aktualisieren.

1. Erstellen Sie ein neues Repository auf GitHub und klonen Sie es
2. Richten Sie ein neues Dokument in Ihrem Repo ein, indem Sie einen der Befehle im Repo-Ordner ausführen:
   ```bash
   # Windows:
   curl -s https://raw.githubusercontent.com/hampoelz/HTL_LaTeX-Template/main/scripts/update.bat -o ..\update.bat && ..\update.bat && del ..\update.bat
   
   # Linux:
   curl -s https://raw.githubusercontent.com/hampoelz/HTL_LaTeX-Template/main/scripts/update.sh -o ../update.sh && bash ../update.sh && rm ../update.sh
   ```
3. Ändern Sie einige Konfigurationen in den Installations- und Aktualisierungsskripten wie [unten beschrieben](#erforderliche-änderungen)
4. Committen und Pushen Sie die Änderungen

# Erforderliche Änderungen