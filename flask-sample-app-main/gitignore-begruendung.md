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