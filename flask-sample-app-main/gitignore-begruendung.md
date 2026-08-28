## Wichtige `.gitignore`-Einträge

Die `.gitignore`-Datei legt fest, welche Dateien und Ordner von Git nicht verfolgt und somit nicht ins Repository aufgenommen werden sollen.

| Eintrag | Was ist das? | Warum ignorieren? |
|---|---|---|
| `__pycache__/` | Python-Cache | Wird automatisch von Python erzeugt und kann jederzeit neu erstellt werden |
| `*.pyc` | Kompilierte Python-Dateien | Werden automatisch von Python erzeugt und müssen nicht versioniert werden |
| `.env` | Umgebungsvariablen | Kann Passwörter, API-Keys, Tokens und andere Secrets enthalten |
| `venv/` | Python Virtual Environment | Enthält lokal installierte Python-Packages und kann sehr gross werden |
| `env/` | Python Virtual Environment | Gleicher Grund wie bei `venv/` |
| `instance/` | Lokale Flask-Instanzdaten | Kann lokale Datenbanken, Konfigurationen und Secrets enthalten |
| `.DS_Store` | macOS-Systemdatei | Wird automatisch von macOS erzeugt und hat nichts mit dem Projekt zu tun |
| `*.log` | Logdateien | Enthalten Laufzeitdaten, können gross werden und ändern sich ständig |

### Beispiel einer `.gitignore` für Python / Flask

```gitignore
__pycache__/
*.pyc
.env
venv/
env/
instance/
.DS_Store
*.log

```
## Fragen zu `.gitignore`

| Frage | Antwort |
|---|---|
| **Welche Dateien oder Ordner entstehen lokal automatisch und gehören nicht ins Repository?** | Zum Beispiel `__pycache__/`, `*.pyc`, `venv/`, `env/`, `*.log` und `.DS_Store`. Diese Dateien werden automatisch von Python, dem Betriebssystem oder anderen Tools erzeugt und können bei Bedarf neu erstellt werden. |
| **Was kann passieren, wenn `.env` nicht in der `.gitignore` aufgeführt ist?** | Die `.env`-Datei kann versehentlich committed und auf GitHub/GitLab gepusht werden. Da sie oft Passwörter, API-Keys, Tokens oder andere Secrets enthält, können sensible Daten veröffentlicht werden. |