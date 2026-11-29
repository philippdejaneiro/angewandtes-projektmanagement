# P01 – Definitionen Projektmanagement

## Slide 1: Angewandtes Projektmanagement

01-DefinitionenProjektmanagement

> **[Visual / Diagram Content]:**
> Logo 

---

## Slide 2: 1. Definitionen „Projektmanagement“

### Inhaltsübersicht

- 1.1 Was ist ein Projekt?
- 1.2 Was ist ein Prozess?
- 1.3 Was sind Programm und Portfolio?
- 1.4 Was ist Projektmanagement?
- 1.5 Projektlebenszyklen
- 1.6 Phasenmodelle Wasserfall

> **[Visual / Diagram Content]:**
> Symbolische Darstellung einer Strategieplanung. Das Piktogramm zeigt Kreuze, einen Kreis wie in einem Tic-Tac-Toe und einen Richtungspfeil, der die Kreuze vermeidet und die Kreise verbindet.

---

## Slide 3: 1.1 Was ist ein Projekt?

### Definition nach PMBOK 6

> **[Visual / Diagram Content]:**
>
> Ein Projekt ist ein **zeitlich begrenztes** Vorhaben mit dem Ziel, ein **einmaliges** Produkt, eine einmalige Dienstleistung oder ein einmaliges Ergebnis zu schaffen.
>
> Die Begriffe „zeitlich begrenztes“ und „einmaliges“ sind grafisch hervorgehoben.
>
> - Zeitliche Begrenzung
> - Neuartig + Einmalig

**Quelle:** /PMBOK6/ 1.2.1

---

## Slide 4: 1.1 Was ist ein Projekt? – Beispiele

### Charakteristika

> **[Visual / Diagram Content]:**
>
> - Zeitliche Begrenzung
> - Neuartig + Einmalig

### Beispiele für Resultate aus Projekten

> **[Visual / Diagram Content]:**
>
> Beispiele für Resultate aus Projekten sind:
>
> - die Pyramiden von Gizeh,
> - die Olympischen Spiele,
> - die Chinesische Mauer,
> - das Taj Mahal,
> - die Veröffentlichung eines Kinderbuchs,
> - der Panamakanal,
> - die Entwicklung von Verkehrsflugzeugen,
> - die Polio-Schutzimpfung,
> - Menschen, die zum Mond reisen,
> - kommerzielle Softwareanwendungen,
> - tragbare Geräte, die das globale Positionsbestimmungssystem (GPS) nutzen, und
> - der Bau der Internationalen Raumstation in der Erdumlaufbahn.

---

## Slide 5: 1.1 Was ist ein Projekt?

### Definition nach DIN 69901

Ein Vorhaben, bei dem innerhalb einer definierten Zeitspanne ein definiertes Ziel erreicht werden soll, und das sich dadurch auszeichnet, dass es im Wesentlichen ein einmaliges Vorhaben ist.

**Quelle:** /DIN69901/

---

## Slide 6: 1.1 Was ist ein Projekt? – Projektziel-Kategorien

### Ziel

> **[Visual / Diagram Content]:**
>
> Die Grafik stellt drei Kategorien von Projektzielen in Form eines Dreiecks dar. Die Kategorien Unternehmensziele, Sachziele und Abwicklungsziele bilden die drei Eckpunkte des Dreiecks. Gestrichelte Linien verbinden die Eckpunkte mit einem gemeinsamen Mittelpunkt.
>
> **Unternehmensziele**
>
> - Erwartungen an das Projekt
> - Gewinnmarge
> - Ressourcennutzung
> - Stückzahlen
> - Marktstrategie
>
> **Sachziele**
>
> - Funktion
> - Leistung
> - Qualität
> - Eigenschaften
>
> **Abwicklungsziele**
>
> - Termine
> - Aufwand / Kosten
> - Transparenz
> - Ablauf
> - Ressourceneinsatz

```mermaid
flowchart TD
    U["Unternehmensziele<br/>Erwartungen an das Projekt<br/>Gewinnmarge<br/>Ressourcennutzung<br/>Stückzahlen<br/>Marktstrategie"]

    Z(("Projektziele"))

    S["Sachziele<br/>Funktion<br/>Leistung<br/>Qualität<br/>Eigenschaften"]

    A["Abwicklungsziele<br/>Termine<br/>Aufwand / Kosten<br/>Transparenz<br/>Ablauf<br/>Ressourceneinsatz"]

    U --- S
    U --- A
    S --- A

    U -.- Z
    Z -.- S
    Z -.- A

    classDef category fill:#e5edf5,stroke:#42668c,color:#222
    classDef center fill:#ffffff,stroke:#42668c,color:#222

    class U,S,A category
    class Z center
```

---

## Slide 7: Was ist ein Projekt?

Projekte und Programme können unterschiedlich wahrgenommen werden, und zwar als

- komplexe Aufgaben
- temporäre Organisationen
- Soziale Systeme

**Quelle:** /PMA31/

Soziales System

---

## Slide 8: 1.1 Was ist ein Projekt? – Zusammenfassung

> **[Visual / Diagram Content]:**
>
> Eine grafische Checkliste fasst die wesentlichen Merkmale eines Projekts zusammen:
>
> - Ziel
> - Zeitliche Begrenzung
> - Begrenzte Ressourcen
> - Projektspezifische Organisation
> - Neuartig + Einmalig
> - Komplex

```mermaid
mindmap
  root((Projekt))
    Ziel
    Zeitliche Begrenzung
    Begrenzte Ressourcen
    Projektspezifische Organisation
    Neuartig und einmalig
    Komplex
```

---

## Slide 9: 1.1 Was ist ein Projekt? – Projekt-Kategorien

> **[Visual / Diagram Content]:**
> Tabellarische Gegenüberstellung von drei Projektkategorien mit typischen Anwendungsbeispielen.

| Investitionsprojekte | Forschungs- & Entwicklungs-Projekte | Organisations- und IT-Projekte |
|---|---|---|
| Bau eines Gebäudes | Entwicklung eines neuen Produktes (z. B. Autos) | Einführung eines neuen Vertriebssystems |
| Einrichtung einer neuen Fertigung | Entwicklung eines Expertensystems | Einführung eines neuen Marketingkonzepts |
| Installation eines PC-Netzwerkes | Entwicklung eines Softwaresystems | Vergrößerung des Marktanteils |
| Anschaffung einer komplexen Anlage | Entwicklung eines Medikaments | Einführung einer neuen Organisationsform |
| ... | ... | Organisation einer Firmenfeier |
| | | Zertifizierung nach einer Norm |
| | | ... |

---

## Slide 10: 1.2 Was ist ein Prozess?

Ein „Prozess“ ist kein „Projekt“:

Nicht alles, was Menschen geplant und organisiert machen, ist ein Projekt.

Die Buchhaltung in einem Unternehmen sollte kein Projekt sein, sondern ein fortlaufender Arbeitsablauf („Prozess“), der sich beständig wiederholt.

Die Einführung einer neuen Methode der Buchhaltung inklusive der dazugehörigen Software stellt allerdings ein Projekt dar, denn sie …

- ist zeitlich begrenzt – irgendwann ist die Buchhaltung umgestellt.
- ist einmalig – die Umstellung der Buchhaltung wird in dieser Form im Unternehmen nie wieder durchgeführt.
- führt zur Schaffung eines Produktes oder einer Dienstleistung – es sollte zumindest festgelegt sein, was am Ende herauskommen soll.

---

## Slide 11: 1.2 Was ist ein Prozess?

### Definition nach PMA

Ein Prozess ist ein klar abgegrenzter **organisatorischer Ablauf**, an dem mehrere Rollen und eine oder mehrere Organisationseinheiten mitwirken. Prozesse bestehen aus einem Bündel von Aufgaben und Tätigkeiten, haben eine **Input-/Output-Beziehung**, ein Start- und Endereignis, ein definiertes Ziel und Ergebnis.

**Quelle:** /PMA31/

> **[Visual / Diagram Content]:**
>
> Die Abbildung stellt einen Prozess als Transformation von Eingangswerten mittels Werkzeugen und Methoden zu Ausgangswerten dar.
>
> **Eingangswerte**
>
> 1. Eingangswert H
> 2. Eingangswert J
>
> **Werkzeuge und Methoden**
>
> 1. Methode A
> 2. Werkzeug C
>
> **Ausgangswerte**
>
> 1. Ausgangswert A
> 2. Ausgangswert B
>
> Quelle: /PMBOK6/ Abb. 1-6

```mermaid
flowchart LR
    I["Eingangswerte<br/>1. Eingangswert H<br/>2. Eingangswert J"]
    P["Werkzeuge und Methoden<br/>1. Methode A<br/>2. Werkzeug C"]
    O["Ausgangswerte<br/>1. Ausgangswert A<br/>2. Ausgangswert B"]

    I --> P --> O

    classDef process fill:#e5edf5,stroke:#42668c,color:#222
    class I,P,O process
```

---

## Slide 12: 1.2 Was ist ein Prozess?

> **[Visual / Diagram Content]:**
> Tabellarische Abgrenzung von Regelprozessen, Linienmaßnahmen, Vorhaben und Projekten.

| Bezeichnung | Beschreibung |
|---|---|
| Regelprozesse | … sind alle laufenden Aufgaben und Tätigkeiten, die nicht den Anspruch der Einmaligkeit erheben und nicht an bestimmte Endtermine im Sinne der Projektterminologie gebunden sind. |
| Linienmaßnahmen | … sind Aufgaben die eindeutig einem Geschäftsbereich, einer Abteilung, einem Ressort zuordbar sind. Für Linienmaßnahmen ist es nicht notwendig, eine eigene Organisation aufzubauen, sondern Entscheidungen werden durch bestehende Hierarchien im Rahmen verfügbarer Jahresbudgets getroffen. |
| Vorhaben | … haben bereits große Ähnlichkeiten mit Projekten. Wie diese tragen sie in der Regel das Merkmal „Einmaligkeit“ und wollen klar umrissene Ziele erreichen. Vorhaben benötigen keine eigene Organisation und sind daher erst einmal Linientätigkeiten. Vielfach werden in der Praxis ressortübergreifende Vorhaben schon als Projekte bezeichnet. |
| Projekte | Ob ein Vorhaben als Projekt durchgeführt werden soll, entscheidet sich erst nach Abwägung bestimmter Entscheidungskriterien, die mehrheitlich in hohem Maß erfüllt sein müssen. |

---

## Slide 13: 1.3 Was sind Programm und Portfolio?

**Quelle:** /PMBOK6/ 1.2.3

**Programm:** Gruppe von Projekten, die koordiniert gemanaged werden.

**Portfolio:** Alle Programme und Projekte eines Unternehmens.

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt ein „Projektportfolio“ als übergeordneten Rahmen, innerhalb dessen sich sowohl Programme als auch einzelne Projekte befinden.
>
> Zwei blau hinterlegte Bereiche tragen jeweils die Bezeichnung „Programm“.
>
> - Das erste Programm enthält drei Projekte.
> - Das zweite Programm enthält vier Projekte.
> - Außerhalb der Programme befinden sich weitere neun einzelne Projekte innerhalb des Projektportfolios.
> - Innerhalb der Programme sind einzelne Projekte durch Verbindungslinien miteinander verknüpft.
>
> Beschriftungen:
>
> - Projektportfolio
> - Programm
> - Projekt
>
> Die Abbildung verdeutlicht, dass Projekte sowohl Bestandteil eines Programms als auch unmittelbar Bestandteil eines Portfolios sein können.

```mermaid
flowchart TB
    subgraph PORT["Projektportfolio"]
        direction LR

        subgraph PRG1["Programm"]
            direction TB
            A1(("Projekt"))
            A2(("Projekt"))
            A3(("Projekt"))

            A1 --- A2
            A2 --- A3
        end

        subgraph PRG2["Programm"]
            direction TB
            B1(("Projekt"))
            B2(("Projekt"))
            B3(("Projekt"))
            B4(("Projekt"))

            B1 --- B2
            B2 --- B3
            B3 --- B4
        end

        P1(("Projekt"))
        P2(("Projekt"))
        P3(("Projekt"))
        P4(("Projekt"))
        P5(("Projekt"))
        P6(("Projekt"))
        P7(("Projekt"))
        P8(("Projekt"))
        P9(("Projekt"))
    end

    classDef project fill:#f9a34b,stroke:#bc7026,color:#222

    class A1,A2,A3,B1,B2,B3,B4,P1,P2,P3,P4,P5,P6,P7,P8,P9 project

    style PORT fill:#ffffff,stroke:#294d79
    style PRG1 fill:#d6eaf8,stroke:#42668c
    style PRG2 fill:#d6eaf8,stroke:#42668c
```

---

## Slide 14: 1.4 Was ist Projektmanagement?

> **[Visual / Diagram Content]:**
>
> Zwei miteinander verbundene Begriffsbereiche, „Projekt“ und „Management“, werden gegenübergestellt. Beide führen gemeinsam zum Begriff „Projektmanagement“.
>
> **Projekt**
>
> - einmaliger Ablauf
> - komplexe Struktur
> - festgelegtes Ziel
> - vorgegebener Abschlusstermin
> - begrenzte Ressourcen
>
> Zugeordnete Begriffe:
>
> - Improvisation
> - Inspiration
>
> **Management**
>
> - Planung
> - Koordinierung
> - Überwachung
> - Steuerung
>
> Zugeordnete Begriffe:
>
> - Routine
> - Ordnung
>
> **Ergebnis der Zusammenführung:** Projektmanagement

```mermaid
flowchart TD
    P["Projekt<br/><br/>Einmaliger Ablauf<br/>Komplexe Struktur<br/>Festgelegtes Ziel<br/>Vorgegebener Abschlusstermin<br/>Begrenzte Ressourcen"]

    M["Management<br/><br/>Planung<br/>Koordinierung<br/>Überwachung<br/>Steuerung"]

    PM["Projektmanagement"]

    P -->|Improvisation und Inspiration| PM
    M -->|Routine und Ordnung| PM

    classDef source fill:#eeeeee,stroke:#666666,color:#222
    classDef result fill:#cccccc,stroke:#666666,color:#222

    class P,M source
    class PM result
```

---

## Slide 15: 1.4 Was ist Projektmanagement?

> **[Visual / Diagram Content]:**
>
> Sechs wabenförmig angeordnete Elemente stellen wesentliche Aufgabenbereiche des Projektmanagements dar.
>
> ### Projektziele
>
> Ermittlung klarer, eindeutiger, erreichbarer und abgestimmter Ziele (und Zwischenziele).
>
> ### Aufbauorganisation
>
> Aufbau einer zeitlich befristeten Projektorganisation mit personifizierten Verantwortungen.
>
> ### Ablauforganisation
>
> Bestimmung des Projektablaufs mit eindeutigen Ergebnissen.
>
> ### Projektplanung
>
> Planung von (realistischen und abgestimmten) Leistungen, Kapazitäten, Kosten und Terminen.
>
> ### Projektführung
>
> Motivation, Engagement und Zusammenarbeit aller Beteiligten.
>
> ### Projektsteuerung
>
> Laufende Überwachung und (sofortige) Steuerung bei Abweichungen.
>
> Die sechs Aufgabenbereiche werden ohne explizite gerichtete Verbindungen dargestellt. Ihre räumliche Anordnung bildet drei Ebenen.

```mermaid
flowchart TB
    Z{{"Projektziele"}}

    subgraph E2[" "]
        direction LR
        AO{{"Aufbauorganisation"}}
        AB{{"Ablauforganisation"}}
    end

    subgraph E3[" "]
        direction LR
        PP{{"Projektplanung"}}
        PF{{"Projektführung"}}
        PS{{"Projektsteuerung"}}
    end

    Z ~~~ AO
    Z ~~~ AB

    AO ~~~ PP
    AO ~~~ PF
    AB ~~~ PF
    AB ~~~ PS

    classDef task fill:#ffffff,stroke:#42668c,color:#222

    class Z,AO,AB,PP,PF,PS task

    style E2 fill:transparent,stroke:transparent
    style E3 fill:transparent,stroke:transparent
```

---

## Slide 16: 1.4 Was ist Projektmanagement? – Das magische Dreieck des Projektmanagements

> **[Visual / Diagram Content]:**
>
> Die drei Aspekte Umfang, Kosten und Zeit werden permanent überprüft und abgeglichen; ein Projekt ist nur erfolgreich, wenn alle drei Aspekte ausreichend erfüllt werden!
>
> Der englische Begriff: **Triple Constraint**
>
> Die drei Dimensionen werden an den Eckpunkten eines Dreiecks dargestellt.
>
> ### Umfang
>
> - Funktion
> - Eigenschaften
> - Leistung
> - Qualität
>
> ### Kosten
>
> - Aufwand/Kosten
> - Transparenz
> - Ressourceneinsatz
>
> ### Zeit
>
> - Termine
> - Ablauf
> - Ressourceneinsatz
>
> Gestrichelte Linien verbinden die drei Eckpunkte mit einem gemeinsamen Mittelpunkt.

```mermaid
flowchart TD
    S["Umfang<br/>Funktion<br/>Eigenschaften<br/>Leistung<br/>Qualität"]

    C["Kosten<br/>Aufwand / Kosten<br/>Transparenz<br/>Ressourceneinsatz"]

    T["Zeit<br/>Termine<br/>Ablauf<br/>Ressourceneinsatz"]

    S --- C
    S --- T
    C --- T

    classDef constraint fill:#e5edf5,stroke:#42668c,color:#222

    class S,C,T constraint
```

---

## Slide 17: 1.5 Projektlebenszyklen

> **[Visual / Diagram Content]:**
>
> Die Grafik stellt zwei gegenläufige Kurven über die Projektdauer dar.
>
> **Horizontale Achse:**
>
> - Projektdauer
>
> **Vertikale Achse:**
>
> - Keine explizite Achsenbeschriftung
> - Keine numerische Skalierung
>
> **Blaue Kurve:**
>
> - Einflussmöglichkeit (der Stakeholder)
> - Zu Projektbeginn hoch
> - Im Projektverlauf kontinuierlich abnehmend
>
> **Rote Kurve:**
>
> - Kosten pro Änderung/Fehler
> - Zu Projektbeginn niedrig
> - Im Projektverlauf kontinuierlich zunehmend
>
> Die beiden Kurven schneiden sich ungefähr in der Mitte des dargestellten Projektverlaufs.
>
> **Text innerhalb der Grafik:**
>
> Es gilt die 10er-Regel:
> Die Umsetzung von Änderungen werden pro Projektphase (die später erläutert werden) um den Faktor 10 teurer!

Die nachfolgende Mermaid-Darstellung bildet den qualitativen Verlauf der beiden Kurven nach. Die Zahlenwerte sind illustrative Rekonstruktionswerte, da die Originalgrafik keine numerische Skalierung enthält.

```mermaid
xychart-beta
    title "Einflussmöglichkeiten und Änderungskosten"
    x-axis "Projektdauer" ["Beginn", " ", "  ", "   ", "    ", "Ende"]
    y-axis "Relativer Verlauf" 0 --> 100

    line [95, 55, 33, 22, 14, 8]
    line [8, 14, 23, 36, 58, 95]
```

Reihenfolge der Datenreihen:

1. Einflussmöglichkeit der Stakeholder
2. Kosten pro Änderung/Fehler

---

## Slide 18: 1.5 Projektlebenszyklen

> **[Visual / Diagram Content]:**
>
> Die Folie stellt drei unterschiedliche Projektlebenszyklen gegenüber: den prognostizierten, den iterativen und den inkrementellen Lebenszyklus.

### Prognostizierter Lebenszyklus

> In einem prognostizierten Lebenszyklus werden Umfang und Inhalt des Projekts, Zeit und Kosten in den Anfangsphasen des Lebenszyklus festgelegt. Jegliche Änderungen an Inhalt und Umfang werden sorgfältig gemanagt. Prognostizierte Lebenszyklen können auch als Wasserfall-Lebenszyklen bezeichnet werden.

**Grafische Zuordnung:** = Wasserfall

### Iterativer Lebenszyklus

> In einem iterativen Lebenszyklus werden Inhalt und Umfang des Projekts in der Regel frühzeitig im Projektlebenszyklus festgelegt, aber Zeit- und Kostenschätzungen werden mit zunehmendem Verständnis des Produkts durch das Team regelmäßig angepasst. Durch die Iterationen wird das Produkt durch eine Reihe wiederholter Zyklen entwickelt, dabei erhöht sich die Funktionalität des Produkts sukzessive.

### Inkrementeller Lebenszyklus

> In einem inkrementellen Lebenszyklus wird der Liefergegenstand durch eine Reihe von Iterationen hergestellt, die innerhalb einer vorgegebenen Frist Funktionalitäten nacheinander hinzufügen. Erst nach der letzten Wiederholung enthält der Liefergegenstand die notwendigen und hinreichenden Fähigkeiten, um als vollständig angesehen zu werden.

**Grafische Zuordnung für den iterativen und inkrementellen Lebenszyklus:** = Agil

> **[Visual / Diagram Content]:**
>
> **Obere Bildfolge**
>
> Vier aufeinanderfolgende Darstellungen illustrieren einen Entwicklungsprozess:
>
> 1. Konzeptuelle Darstellung auf einer Tafel
> 2. Entwurf mittels Zeichnungen und Stift
> 3. Umsetzung mittels Computer und Tastatur
> 4. Ergebnis in Form einer Smartphone-Anwendung
>
> Unter den Darstellungen befinden sich Personengruppen und Rückkopplungspfeile mit der wiederkehrenden Beschriftung „Feedback and adapt“.
>
> **Untere Bildfolge**
>
> Vier aufeinanderfolgende Darstellungen illustrieren den schrittweisen Aufbau eines Hauses:
>
> 1. Fundament und erste tragende Elemente
> 2. Tragstruktur des Gebäudes
> 3. Erweiterter Gebäudeaufbau
> 4. Fertiggestelltes Haus
>
> Auch hier befinden sich unter den Darstellungen Personengruppen und Rückkopplungspfeile mit der Beschriftung „Feedback and adapt“.
>
> Die beiden Bildfolgen verdeutlichen wiederholte Rückmeldungen und Anpassungen während der Entwicklung eines Produkts beziehungsweise beim schrittweisen Aufbau eines Liefergegenstands.

### Diagram: Prognostizierter Lebenszyklus

```mermaid
flowchart LR
    A["Umfang, Inhalt,<br/>Zeit und Kosten festlegen"]
    B["Projektdurchführung"]
    C["Fertiggestellter Liefergegenstand"]

    A --> B --> C
```

### Diagram: Iterativer Lebenszyklus

```mermaid
flowchart LR
    A["Konzept"]
    B["Entwurf"]
    C["Umsetzung"]
    D["Anwendung"]

    A --> B --> C --> D

    B -.->|Feedback and adapt| A
    C -.->|Feedback and adapt| B
    D -.->|Feedback and adapt| C
```

### Diagram: Inkrementeller Lebenszyklus

```mermaid
flowchart LR
    A["Fundament"]
    B["Tragstruktur"]
    C["Erweiterter Gebäudeaufbau"]
    D["Fertiggestelltes Haus"]

    A --> B --> C --> D

    A --> F1["Feedback and adapt"]
    B --> F2["Feedback and adapt"]
    C --> F3["Feedback and adapt"]

    F1 -.-> B
    F2 -.-> C
    F3 -.-> D
```

---

## Slide 19: 1.6 Projektphasen im Wasserfall-Lebenszyklus

- Jedes Projekt wird in eigenständige Zeitabschnitte (= Phasen) unterteilt.
- Die Bezeichnungsweisen für die Phasen sind je nach Projekt(gegenstand) unterschiedlich.
- Während einer Phase müssen bestimmte Tätigkeiten durchgeführt werden, die (vorab) definiert sind; vorgegeben sind aber die Kick-Off-Sitzung zu Projektbeginn und die Kick-Out-Sitzung zum Abschluss des Projekts.
- Jede Phase wird durch einen „Meilenstein“, d. h. durch ein überprüfbares Ergebnis (Liefergegenstand) mit Liefertermin abgeschlossen.
- Zu einem Meilenstein gehören oftmals „Quality Gates“, die zur Überprüfung des Projektmanagementprozesses und des Projektgegenstands dienen.
- Phasenmodelle sind vielfach bereits durch Firmen-, Branchen- oder sonstige Vorgaben vorbestimmt.
- In der vereinfachten Darstellung finden sich nur die „Phasenelemente“.

---

## Slide 20: 1.6 Projektphasen im Wasserfall-Lebenszyklus – Minimalmodell

> **[Visual / Diagram Content]:**
>
> Das Minimalmodell eines Projektlebenszyklus besteht aus vier aufeinanderfolgenden Phasen:
>
> 1. Vorprojekt / Start
> 2. Planung
> 3. Realisierung
> 4. Abschluss
>
> Die Phase „Vorprojekt / Start“ wird beispielhaft in vier weitere Unterphasen unterteilt:
>
> 1. Startphase
> 2. Arbeitsphase
> 3. Überprüfungs- & Steuerungsphase
> 4. Abschlussphase
>
> Die grafische Darstellung erfolgt durch aufeinanderfolgende Pfeilelemente. Gestrichelte Verbindungslinien verdeutlichen die Unterteilung einer übergeordneten Phase in weitere Phasen.

```mermaid
flowchart TB
    subgraph MAIN["Projektlebenszyklus"]
        direction LR
        A["Vorprojekt / Start"]
        B["Planung"]
        C["Realisierung"]
        D["Abschluss"]

        A --> B --> C --> D
    end

    subgraph DETAIL["Unterphasen"]
        direction LR
        A1["Startphase"]
        A2["Arbeitsphase"]
        A3["Überprüfungs- und<br/>Steuerungsphase"]
        A4["Abschlussphase"]

        A1 --> A2 --> A3 --> A4
    end

    A -.-> A1

    classDef phase fill:#e5edf0,stroke:#42668c,color:#222
    classDef subphase fill:#ffffff,stroke:#666666,color:#222

    class A,B,C,D phase
    class A1,A2,A3,A4 subphase
```

### Anmerkungen

- Jede Phase lässt sich wiederum in weitere (Unter-)Phasen unterteilen!
- Jede Phase für sich verläuft nicht (unbedingt) statisch-linear, sondern kann auch Iterationen aufweisen (siehe nächste Folie).
- Es existieren etliche Phasenmodelle (abgeleitet aus den Vorgehensmodellen), die eine vom Projektgegenstand abhängige Struktur aufweisen.
- Vorgehensmodell = Phasenmodell + Projektprozesse
- Zwei Beispiele für Vorgehensmodelle: HOAI (Bauwesen), V-Modell-XT (Softwareentwicklung)

---

## Slide 21: 1.6 Projektphasen im Wasserfall-Lebenszyklus – Beispiele

### HOAI (Honorarordnung für Architekten und Ingenieure)

> **[Visual / Diagram Content]:**
>
> Neun aufeinanderfolgende Leistungsphasen werden als Pfeilelemente dargestellt:
>
> 1. Grundlagenermittlung
> 2. Vorplanung
> 3. Entwurfsplanung
> 4. Genehmigungsplanung
> 5. Ausführungsplanung
> 6. Vorbereitung Vergabe
> 7. Mitwirkung Vergabe
> 8. Bauüberwachung
> 9. Objektbetreuung

```mermaid
flowchart LR
    A["Grundlagen-<br/>ermittlung"]
    B["Vorplanung"]
    C["Entwurfs-<br/>planung"]
    D["Genehmigungs-<br/>planung"]
    E["Ausführungs-<br/>planung"]
    F["Vorbereitung<br/>Vergabe"]
    G["Mitwirkung<br/>Vergabe"]
    H["Bauüberwachung"]
    I["Objektbetreuung"]

    A --> B --> C --> D --> E --> F --> G --> H --> I

    classDef phase fill:#e5edf0,stroke:#42668c,color:#222

    class A,B,C,D,E,F,G,H,I phase
```

### SW-Entwicklung

> **[Visual / Diagram Content]:**
>
> Sieben aufeinanderfolgende Phasen der Softwareentwicklung werden als Pfeilelemente dargestellt:
>
> 1. Aufgabenanalyse
> 2. Systemplanung
> 3. Detailplanung
> 4. Realisierung
> 5. Installation
> 6. Abnahme
> 7. Pflege

```mermaid
flowchart LR
    A["Aufgabenanalyse"]
    B["Systemplanung"]
    C["Detailplanung"]
    D["Realisierung"]
    E["Installation"]
    F["Abnahme"]
    G["Pflege"]

    A --> B --> C --> D --> E --> F --> G

    classDef phase fill:#e5edf0,stroke:#42668c,color:#222

    class A,B,C,D,E,F,G phase
```

### Anmerkungen

- Die Phasen sind nicht immer klar voneinander zu trennen.
- Rücksprünge und Iterationen zwischen den Phasen treten in der Praxis oftmals auf.
- Typische Werte: 4-7 Phasen (und Meilensteine) pro Projekt.

---

## Slide 22: 1.6 Projektphasen im Wasserfall-Lebenszyklus – Meilensteinplan

- Ein Meilenstein fasst vordefinierte Ereignisse (Richtgrößen, Kontrollpunkte) zusammen.
- Ein Meilenstein hat einen festen (Abschluss-)Termin.
- Der Meilensteinplan benennt alle Meilensteine und ist die Basis für die Kontrolle des Projekts.
- Der Meilensteinplan verwendet nur eindeutig messbare Ereignisse.

### Beispiel eines Meilensteinplans

> **[Visual / Diagram Content]:**
>
> Die Grafik zeigt einen tabellarischen Meilensteinplan für ein Bauprojekt. Vier Meilensteine werden entlang einer monatlichen Zeitachse dargestellt.
>
> **Zeitachse:**
>
> Jan, Feb, Mär, Apr, Mai, Jun, Jul, Aug, Sep, Okt, Nov, Dez, Jan
>
> **Meilensteine und grafische Symbole:**
>
> - Planungen fertig: orangefarbenes Dreieck
> - Rohbau fertig: gelbes Parallelogramm
> - Richtfest: hellblauer Kreis
> - Einzug: violettes Rechteck

| Nr. | Meilenstein | Termin | Symbol |
|---:|---|---|---|
| 1 | Planungen fertig | Februar | Orangefarbenes Dreieck |
| 2 | Rohbau fertig | April | Gelbes Parallelogramm |
| 3 | Richtfest | August | Hellblauer Kreis |
| 4 | Einzug | November | Violettes Rechteck |

> **[Visual / Diagram Content]:**
>
> Legende der Originalgrafik:
>
> - Planungen
> - Rohbau
> - Richtfest
> - Einzug

```mermaid
gantt
    title Meilensteinplan
    dateFormat YYYY-MM-DD
    axisFormat %b
    tickInterval 1month

    section Bauprojekt
    Planungen fertig : milestone, m1, 2026-02-15, 0d
    Rohbau fertig    : milestone, m2, 2026-04-15, 0d
    Richtfest        : milestone, m3, 2026-08-15, 0d
    Einzug           : milestone, m4, 2026-11-15, 0d
```

### Formulierung eines Meilensteins

> **[Visual / Diagram Content]:**
>
> Formulierung eines Meilensteins
>
> Ein Beispiel für eine präzise Meilensteinformulierung ist:
>
> „Vertriebsplan für Neuprodukt nach den Regeln des Projektmanagementleitfadens vom Team ausgearbeitet und vom Lenkungsausschuss akzeptiert.“

Ist das Vorgehensmodell bereits fest vorgegeben, so müssen die Meilensteine nicht mehr definiert werden, sondern nur noch die Termine, wann sie erreicht werden!

---
