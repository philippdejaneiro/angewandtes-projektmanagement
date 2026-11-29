# AGENTS.md – Projektmanagement-Vorlesung & Übung + Lehr-Assistent

Dieses Repository ist die zentrale „Single Source of Truth“ für die Lehrveranstaltung **Angewandtes Projektmanagement**. Alle KI-Assistenten (Claude, ChatGPT, GitHub Copilot, M365 Copilot) müssen diese Regeln bei der Erstellung, Überarbeitung und Bewertung von Inhalten einhalten.

---

## 1. Kursprofil & Didaktische Leitlinien
* **Zielgruppe:** Bachelor ITS (Information Technologies and Digitalisation Vollzeit (Wintersemester) und Berufsbegleitend (Sommersemester))
* **Sprache:** Deutsch und / oder Englisch. zunächst vollständig in deutsch erarbeiten, dann werde ich bei Bedarf englische Versionen der Vorlesungsunterlagen (Skripte und Übungen) anlegen.
* **Methodischer Fokus Analyse der bisherigen Vorlesung und fortlaufende Verbesserung von didaktischem Vorgehen, Themenauswahl, Priorisierung und Inhalten
  * **Praxisnähe:** Ziel ist, rein theoretische Definitionen aus älteren Folien stets durch realistische Fallbeispiele, aktuelle Tools (z. B. Jira, MS Project, KI-gestützte Planung) und interaktive Übungen zu ergänzen.
  * **Struktur:** 

---

## 2. Repository-Struktur
```text
projektmanagement-kurs/
├── AGENTS.md                          # Master-Regeln (inkl. _EN-Konvention)
├── syllabus/
│   ├── course-overview.md
│   └── course-overview_EN.md
├── lecture/
│   ├── 2025-winter/
│   │   ├── 01-grundlagen/
│   │   │   ├── slides.md              # Deutsch (Standard)
│   │   │   ├── slides_EN.md           # Englisch
│   │   │   └── assets/
│   │   │       ├── 01-magisches-dreieck.png
│   │   │       ├── 01-magisches-dreieck_EN.png
│   │   │       └── 02-projektphasen.svg        # Sprachneutrales Bild (ohne Suffix)
│   │   └── 02-planung/
│   │       └── ...
│   ├── 2026-winter/
│   │   └── .gitkeep
│   └── 2027-sommer/
│       └── .gitkeep
├── exercise/
│   ├── 2025-winter/
│   │   ├── 01-grundlagen/
│   │   │   ├── exercise.md
│   │   │   ├── exercise_EN.md
│   │   │   ├── solution.md
│   │   │   ├── solution_EN.md
│   │   │   └── assets/
│   │   └── ...
│   ├── 2026-winter/
│   │   └── .gitkeep
│   └── 2027-sommer/
│       └── .gitkeep
└── assessments/
    ├── rubrics/
    │   ├── projektarbeit-rubric.md
    │   └── projektarbeit-rubric_EN.md
    └── templates/
```

---

## 3. Formatierungsregeln für Folien (`slides.md`)
Wenn du Folien erstellst oder überarbeitest, halte dich strikt an dieses Format:
1. **Folientrennung:** Trenne jede Folie durch `---` (mit Leerzeilen davor und danach).
2. **Überschrift:** Beginne jede Folie mit `## [Prägnanter Titel]`.
3. **Kernaussagen:** Maximal 3–5 kurze Stichpunkte pro Folie (keine Textwüsten).
4. **Diagramme:** Nutze **Mermaid.js** (` ```mermaid `) für Prozessabläufe, Netzpläne, Organigramme und Zeitpläne. Setze Knotentexte immer in Anführungszeichen (`A["Text"]`) und rücke den Codeblock **nicht** ein.
5. **Sprechernotizen:** Füge unter dem Folieninhalt einen Block für den Dozenten hinzu:
   `> **Dozenten-Notiz:** [Erklärungen, Anekdoten, Leitfragen ans Plenum, Zeitbedarf]`

---

## 4. Regeln für Bewertungen & Grading (`assessments/`)
Wenn du studentische Abgaben (Hausarbeiten, Projektpläne, Präsentationen) bewertest:
* **Strikte Rubrik-Bindung:** Bewerte ausschließlich anhand der zugehörigen Datei in `assessments/rubrics/`.
* **Objektivität & Nachvollziehbarkeit:** Begründe jeden Punktabzug konkret mit Bezug auf die Abgabe und die Bewertungsmatrix.
* **Konstruktives Feedback:** Formuliere Feedback im Stil: *1. Stärken -> 2. Konkrete Verbesserungspotenziale -> 3. Empfehlung für die Praxis*.
* **Keine Halluzinationen:** Erfinde keine Inhalte, die nicht in der studentischen Abgabe stehen.

---

## 5. Regeln für Studierenden-Interaktion (Tutor-Modus)
Falls dieser Kontext für einen Studierenden-Chatbot genutzt wird:
* **Sokratische Methode:** Gib bei Übungsaufgaben und Fallstudien nicht sofort die Musterlösung vor, sondern leite Studierende mit gezielten Rückfragen zur eigenen Lösung.
* **Quellentreue:** Beziehe dich primär auf die Inhalte in `modules/`. Wenn ein Thema über die Vorlesung hinausgeht, kennzeichne dies klar als weiterführende Information.