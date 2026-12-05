# ⚙️ Quizly – Zentrale GitHub-Vorlagen (`.github`)

Dieses Repository ist die zentrale Steuerungsstelle für das Hochschulprojekt **Quizly (Hochschulprojekt)**.

Alle hier abgelegten Vorlagen und Richtlinien werden von GitHub **automatisch in sämtliche anderen Repositories** unserer Organisation (`organisation`, `backend`, `datenbanken`, `frontend-web`, `frontend-app`) vererbt. Änderungen an Vorlagen müssen daher nur an dieser einen Stelle gepflegt werden.

---

## 📂 Enthaltene Dateien & Zweck

| Pfad | Funktion |
| :--- | :--- |
| `.github/ISSUE_TEMPLATE/01_aufgabe.yml` | Formular für neue Entwicklungs- oder Orga-Aufgaben (inkl. frei bearbeitbarer Abnahmekriterien) |
| `.github/ISSUE_TEMPLATE/02_bug_report.yml` | Formular zum strukturierten Melden von Fehlern und Bugs |
| `.github/ISSUE_TEMPLATE/config.yml` | Verhindert leere, unstrukturierte Tickets (`blank_issues_enabled: false`) |
| `.github/PULL_REQUEST_TEMPLATE.md` | Einheitliche Checkliste vor jedem Merge in den `main`-Branch |
| `CONTRIBUTING.md` | Verbindliche Git-Spielregeln für die Zusammenarbeit im gesamten Kurs |

---

## 🤖 Automatische Verknüpfung mit dem Project-Board

Alle über unsere Vorlagen erstellten Issues werden **automatisch** unserem zentralen GitHub Project **`Quizly (Hochschulprojekt)`** hinzugefügt und dort anhand des Herkunfts-Repositories direkt dem passenden Team-Tab zugeordnet.

**Wichtig beim Erstellen eines Issues:**
1. **Assignees:** Direkt die zuständige Person auswählen.
2. **Labels:** Passende Priorität setzen:
   * `🔴 Muss` – Zwingend für Prototyp / Abgabe erforderlich
   * `🟡 Soll` – Wichtige Erweiterung nach dem MVP
   * `🟢 Kann` – Optionale Idee (falls Zeit bleibt)
   * *(Im Repo `organisation` zusätzlich `Gestaltung` für Design-/Branding-Aufgaben)*

---

## 🔒 Hinweis zur Sichtbarkeit

Dieses Repository steht bewusst auf **Public**, damit GitHub die zentrale Vererbung der Vorlagen für unsere Organisation aktiviert.  
Es enthält **keinerlei Quellcode, Projektdaten oder personenbezogene Informationen** – alle Arbeits-Repositories sowie das GitHub Project sind vollständig **Private**.
