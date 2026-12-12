# P04 – Wirtschaftlichkeitsprüfung

---

## Slide 1: Angewandtes Projektmanagement

04-Wirtschaftlichkeitsprüfung

> **[Visual / Diagram Content]:**
>
> Ein Piktogramm zeigt eine Hand, die ein ansteigendes Balkendiagramm mit einem nach oben gerichteten Trendpfeil trägt. Es symbolisiert wirtschaftliches Wachstum und Wertschöpfung.

---

## Slide 2: Wirtschaftlichkeitsprüfung – Motivation

Projekte sollen wirtschaftlich sein, d. h. Gewinne für das Unternehmen bringen.

Daher sind vorab Untersuchungen, Berechnungen und Betrachtungen durchzuführen, die …

- nachvollziehbar und überprüfbar sind
- von allen Beteiligten als relevant anerkannt werden
- im Projektverlauf überprüft und ggf. korrigiert werden können und
- auch zur Projektabnahme herangezogen werden können.

---

## Slide 3: Wirtschaftlichkeitsprüfung – Übersicht

Im Folgenden werden 4 Methoden exemplarisch vorgestellt:

- Vorab-Prüfschema
- Business Case
- Startup / Elevator Pitch
- Nutzwertanalyse

---

## Slide 4: Wirtschaftlichkeitsprüfung – Vorab-Prüfschema

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt ein Entscheidungsdiagramm zur systematischen Vorabprüfung einer Projektidee.
>
> Die Projektidee wird hinsichtlich ihrer Vereinbarkeit mit dem Unternehmensleitbild, ihrer strategischen Ausrichtung, ihres wirtschaftlichen Beitrags sowie der Verfügbarkeit von Know-how und Kapazitäten untersucht.
>
> Abhängig von den Antworten auf die einzelnen Prüffragen wird die Projektidee entweder dem Management vorgelegt oder eliminiert.

### Prüffragen und Entscheidungspfade

| Prüffrage | JA | NEIN |
|---|---|---|
| Ist die Projektidee mit dem Unternehmensleitbild vereinbar? | Ausrichtung auf strategische Ziele des Unternehmens prüfen | Projektidee wird eliminiert |
| Ausrichtung auf strategische Ziele des Unternehmens | Notwendiges Know-how prüfen | Wirtschaftlichkeitssteigerung prüfen |
| Wirtschaftlichkeitssteigerung? | Notwendiges Know-how prüfen | Projektidee wird eliminiert |
| Ist das notwendige Know-how vorhanden? | Ausreichende Kapazitäten prüfen | Prüfen, ob Know-how zu einem annehmbaren Preis erhältlich ist |
| Ist es zu einem annehmbaren Preis erhältlich? | Ausreichende Kapazitäten prüfen | Projektidee wird eliminiert |
| Sind ausreichende Kapazitäten vorhanden? | Projektidee wird dem Management vorgelegt | Prüfen, ob Kapazitäten zu einem annehmbaren Preis erhältlich sind |
| Sind sie zu einem annehmbaren Preis erhältlich? | Projektidee wird dem Management vorgelegt | Projektidee wird eliminiert |

```mermaid
flowchart TD
    A{"Ist die Projektidee mit dem<br/>Unternehmensleitbild vereinbar?"}

    B{"Ausrichtung auf strategische<br/>Ziele des Unternehmens"}

    C{"Wirtschaftlichkeitssteigerung?"}

    D{"Ist das notwendige<br/>Know-how vorhanden?"}

    E{"Ist es zu einem annehmbaren<br/>Preis erhältlich?"}

    F{"Sind ausreichende<br/>Kapazitäten vorhanden?"}

    G{"Sind sie zu einem annehmbaren<br/>Preis erhältlich?"}

    YES["Projektidee wird dem<br/>Management vorgelegt!"]

    NO["Projektidee wird eliminiert!"]

    A -->|JA| B
    A -->|NEIN| NO

    B -->|JA| D
    B -->|NEIN| C

    C -->|JA| D
    C -->|NEIN| NO

    D -->|JA| F
    D -->|NEIN| E

    E -->|JA| F
    E -->|NEIN| NO

    F -->|JA| YES
    F -->|NEIN| G

    G -->|JA| YES
    G -->|NEIN| NO

    classDef decision fill:#eeeeee,stroke:#666666,color:#222
    classDef positive fill:#dcefdc,stroke:#548454,color:#222
    classDef negative fill:#f8d7da,stroke:#bb4444,color:#222

    class A,B,C,D,E,F,G decision
    class YES positive
    class NO negative
```

---

## Slide 5: Wirtschaftlichkeitsprüfung – Business Case

Der „Business Case“ ist ein Dokument oder eine Zusammenstellung von Dokumenten, welches wirtschaftliche und sonstige (Vorab-)Bewertungen eines Projekts an einer zentralen Stelle erfasst.

> „Szenario zur betriebswirtschaftlichen Beurteilung einer Investition. Auch ein Projekt stellt aus Sicht des Auftraggebers eine Investition dar. Der Business Case eines Projekts beschreibt, wie und in welchem Zeitraum seine Ergebnisse dem auftraggebenden Unternehmen Gewinn bringen.“

Generell sollte der Business Case zu einem Projekt bereits vor Projektstart vorliegen. Form und Umfang des Business Case sind jedoch nicht festgelegt.

Empfänger des Business Case ist (in erster Linie) das Management der Organisation, welches ein Projekt beauftragen möchte sowie die „Projektverantwortlichen“, die das Projekt umsetzen möchten.

Der Business Case ist ein internes Dokument, sollte also im Allgemeinen nicht an Kunden weitergereicht werden.

---

## Slide 6: Wirtschaftlichkeitsprüfung – Business Case

### Laut PMBOK v7

> **[Visual / Diagram Content]:**
>
> A business case can contain information about strategic alignment, assessment of risk exposure, economic feasibility study, return on investments, expected key performance measures, evaluations, and alternative approaches. The business case may state the intended value contribution of the project outcome in qualitative or quantitative terms, or both. A business case contains at least these supporting and interrelated elements:
>
> - **Business need.** Business provides the rationale for the project, explaining why the project is undertaken. It originates with the preliminary business requirements, which are reflected in the project charter or other authorizing document. It provides details about the business goals and objectives. The business need may be intended for the performing organization, a client organization, a partnership of organizations, or public welfare. A clear statement of the business need helps the project team understand the business drivers for the future state and allows the project team to identify opportunities or problems to increase the potential value from the project outcome.
>
> - **Project justification.** Project justification is connected to business need. It explains why the business need is worth the investment and why it should be addressed at this time. The project justification is accompanied by a cost-benefit analysis and assumptions.
>
> - **Business strategy.** Business strategy is the reason for the project and all needs are related to the strategy to achieve the value.

### Structure of the Business Case

The following diagram is a supplementary visualization of the three interrelated elements described in the original text.

```mermaid
flowchart TD
    BC["Business Case"]

    BN["Business Need"]
    PJ["Project Justification"]
    BS["Business Strategy"]

    BC --- BN
    BC --- PJ
    BC --- BS

    BN --- PJ
    BN --- BS
    PJ --- BS

    BN --> N1["Business goals and objectives"]
    BN --> N2["Business requirements"]
    BN --> N3["Opportunities and problems"]

    PJ --> J1["Investment justification"]
    PJ --> J2["Timing"]
    PJ --> J3["Cost-benefit analysis"]
    PJ --> J4["Assumptions"]

    BS --> S1["Strategic alignment"]
    BS --> S2["Value contribution"]

    classDef central fill:#bdd3e8,stroke:#42668c,color:#222
    classDef element fill:#e5edf5,stroke:#42668c,color:#222
    classDef detail fill:#ffffff,stroke:#999999,color:#222

    class BC central
    class BN,PJ,BS element
    class N1,N2,N3,J1,J2,J3,J4,S1,S2 detail
```

**Quelle:** /PMBOK7/

---

## Slide 7: Business Case – Möglicher Aufbau und Inhalt

Ein Aufbau des Business Case könnte sein:

- Präambel
- Umfang des Projekts
- Einordnung des Projekts im Unternehmenskontext
- (Möglicher) Projektsponsor
- Risiken und Chancen des Projekts
- Kritische Erfolgs- und Misserfolgsfaktoren
- Möglicher Zeitplan
- Prognostizierte Kosten
- Prognostizierter Nutzen
- Prognostizierte Erlöse
- Empfehlung und Zusammenfassung

---

## Slide 8: Wirtschaftlichkeitsprüfung – Business Case

> **[Visual / Diagram Content]:**
>
> [TRANSCRIPTION PENDING]
>
> Die Folienüberschrift ist im extrahierten PDF-Text vorhanden. Weitere Inhalte beziehungsweise eingebettete visuelle Elemente konnten nicht abgerufen werden.
>
> Eine vollständige Transkription dieser Folie erfordert die erneute Betrachtung der Originalseite. Es wurden keine vermuteten Inhalte ergänzt.

---

## Slide 9: Wirtschaftlichkeitsprüfung – Startup Pitch

> **[Visual / Diagram Content]:**
>
> Die eingebettete Infografik trägt den Titel „So gliederst du dein Pitch Deck“.
>
> Sie zeigt zwölf Themenbereiche eines Pitch Decks in einer Anordnung aus drei Spalten und vier Zeilen.
>
> Jeder Themenbereich enthält eine Überschrift, ein Piktogramm und mehrere Stichpunkte.

### So gliederst du dein Pitch Deck

#### 1. Die Titelseite

- Unternehmensname
- Logo
- Anlass, Ort, Datum

#### 2. Deine Mission

- Geschäftsidee in einem Satz
- Ziel: Begeisterung wecken

#### 3. Das Problem

- Welchen Bedarf stillst du bei Kund*innen?
- Welches Problem löst du?
- Tipp: Zielgruppenperspektive im Vordergrund

#### 4. Die Lösung

- Deine Antwort auf das Problem
- Das Alleinstellungsmerkmal deines Angebotes

#### 5. Dein Team

- Vorstellung der Teammitglieder und ihrer Fähigkeiten/bisherigen Erfolge
- Ziel: Vertrauen gewinnen

#### 6. Das Geschäftsmodell

- Wie willst du Geld verdienen?
- Zeige erste Zahlen als Evidenz
- Break-even-Point

#### 7. Markt & Kundschaft

- Wer sind deine Kund*innen?
- Beweis, dass deine Lösung einen Markt hat
- Zielgruppen- & Marktanalyse

#### 7. Deine Konkurrenz

- Zeig, dass du dich mit deiner Branche beschäftigt hast
- Wettbewerbsanalyse

#### 9. Marketing & Vertrieb

- Wie werde ich bekannt?
- Wie bringe ich mein Produkt an Kund*innen?
- Marketing- & Vertriebsstrategie

#### 10. Deine Meilensteine

- Welche Ziele hast du bisher erreicht?
- Eindruck schinden

#### 11. Die Finanzierung

- Nenne pointiert deinen Finanzbedarf
- Liste deine Ausgaben auf und erklär diese
- Zeig, dass dein Unternehmen skalierbar ist

#### 12. Das Finale

- Deine Zukunftsvision
- Was lässt sich gemeinsam erreichen?

**Transkriptionshinweis:** Die Originalgrafik verwendet die Nummer 7 zweimal. Der Abschnitt „Deine Konkurrenz“ entspricht seiner Position nach dem achten Themenbereich. Die Originalnummerierung wurde beibehalten.

### Struktur des Pitch Decks

Die folgende Mermaid-Grafik rekonstruiert die Anordnung der zwölf Themenbereiche in drei Spalten und vier Zeilen.

```mermaid
flowchart LR
    subgraph C1[" "]
        direction TB

        A1["1. Die Titelseite"]
        A2["2. Deine Mission"]
        A3["3. Das Problem"]
        A4["4. Die Lösung"]

        A1 ~~~ A2
        A2 ~~~ A3
        A3 ~~~ A4
    end

    subgraph C2[" "]
        direction TB

        B1["5. Dein Team"]
        B2["6. Das Geschäftsmodell"]
        B3["7. Markt & Kundschaft"]
        B4["7. Deine Konkurrenz"]

        B1 ~~~ B2
        B2 ~~~ B3
        B3 ~~~ B4
    end

    subgraph C3[" "]
        direction TB

        D1["9. Marketing & Vertrieb"]
        D2["10. Deine Meilensteine"]
        D3["11. Die Finanzierung"]
        D4["12. Das Finale"]

        D1 ~~~ D2
        D2 ~~~ D3
        D3 ~~~ D4
    end

    C1 ~~~ C2
    C2 ~~~ C3

    classDef item fill:#d6efeb,stroke:#62bdb2,color:#222

    class A1,A2,A3,A4,B1,B2,B3,B4,D1,D2,D3,D4 item

    style C1 fill:transparent,stroke:transparent
    style C2 fill:transparent,stroke:transparent
    style C3 fill:transparent,stroke:transparent
```

**Quelle:** https://gruenderplattform.de/ratgeber/pitch

---

## Slide 10: Wirtschaftlichkeitsprüfung – Startup Pitch

### Das AIDA-Modell

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt das AIDA-Modell in Form eines nach unten spitz zulaufenden Trichters.
>
> Der Trichter besteht aus vier horizontalen Segmenten, die mit den Buchstaben A, I, D und A beschriftet sind.
>
> Links neben dem Trichter befindet sich ein nach unten gerichteter Pfeil mit der Beschriftung „INVESTITIONSWUNSCH“.
>
> Jedem Segment sind eine englische Bezeichnung, eine deutsche Beschreibung und ein Piktogramm zugeordnet.

| Buchstabe | Bezeichnung in der Grafik | Beschreibung | Piktogramm |
|---|---|---|---|
| A | AWARENESS | Aufmerksamkeit erzeugen | Auge |
| I | INTEREST | Interesse wecken | Fadenkreuz |
| D | DESIRE | Verlangen auslösen | Herz |
| A | ACTION | Handlung auffordern | Geöffnete Hand |

### 1. Attention

Zum Start musst du erreichen, dass dein Gegenüber dir überhaupt zuhört. Zu diesem Zweck eignen sich besonders gut originelle Vergleiche, Beispiele oder auch eine überraschende Frage.

### 2. Interest

Dann gilt es, Interesse für dich und deine Idee hervorzurufen und neugierig zu machen. Dazu ist es sinnvoll, einen persönlichen Bezug zu deinem Gegenüber herzustellen.

Vielleicht kennt ja auch deine Ansprechperson die Probleme deiner Zielgruppe, die du mit deinem Angebot lösen wirst?

### 3. Desire

Im vorletzten Schritt deines Elevator Pitches solltest du das Interesse deines Gegenübers in den dringenden Wunsch umwandeln, in dein Startup einzusteigen.

Warum sollte er oder sie sich diese Chance auf keinen Fall entgehen lassen?

### 4. Action

Am Schluss steht eine konkrete Handlungsaufforderung. Dein Gegenüber weiß jetzt, worum es dir geht und möchte im Idealfall gerne dabei sein, wenn deine Geschäftsidee durch die Decke geht.

Bevor die Fahrstuhltür aufgeht und sich eure Wege wieder trennen, solltest du vorgeben, wie es weiter geht. Vereinbare ein Telefonat oder einen Gesprächstermin, um deine Präsentation fortzusetzen.

```mermaid
flowchart TD
    A["A – Awareness / Attention<br/>Aufmerksamkeit erzeugen"]
    I["I – Interest<br/>Interesse wecken"]
    D["D – Desire<br/>Verlangen auslösen"]
    AC["A – Action<br/>Handlung auffordern"]

    A --> I --> D --> AC

    classDef aida fill:#ff3366,stroke:#cc2244,color:#ffffff

    class A,I,D,AC aida
```

**Transkriptionshinweis:** In der Originalgrafik steht „Awareness“, während der begleitende Text „Attention“ verwendet. Beide Bezeichnungen wurden entsprechend ihrer ursprünglichen Verwendung übernommen.

**Quelle:** https://gruenderplattform.de/startup-gruenden/elevator-pitch

---

## Slide 11: Wirtschaftlichkeitsprüfung – Nutzwertanalyse: Motivation

Die Nutzwertanalyse ist ein Werkzeug zur Ermittlung des Nutzens von mehreren alternativen (Projekt-)Szenarien oder Optionen.

Anhand von (selbst zusammengestellten) Kriterien werden für die einzelnen Optionen Nutzwerte bestimmt und diese dann gegenübergestellt, um so bei der Entscheidungsfindung eine Hilfestellung zu bieten.

Die Nutzwertanalyse kommt bevorzugt dann zum Einsatz, wenn reine Wirtschaftlichkeitsbetrachtungen zur Bewertung von Projekten nicht ausreichend erscheinen.

Die Nutzwertanalyse ist eine Methodik, die die Entscheidungsfindung bei komplexen Problemen rational unterstützen soll.

### Grundprinzip der Nutzwertanalyse

Die folgende Mermaid-Darstellung visualisiert das im Text beschriebene Vorgehen.

```mermaid
flowchart TD
    A["Alternative Projektszenarien<br/>oder Optionen"]

    K["Bewertungskriterien"]

    B["Bewertung der einzelnen Optionen"]

    N["Ermittlung der Nutzwerte"]

    V["Gegenüberstellung der Nutzwerte"]

    E["Unterstützung der Entscheidungsfindung"]

    A --> B
    K --> B

    B --> N --> V --> E

    classDef step fill:#e5edf5,stroke:#42668c,color:#222
    classDef result fill:#dcefdc,stroke:#548454,color:#222

    class A,K,B,N,V step
    class E result
```

---

## Slide 12: Wirtschaftlichkeitsprüfung – Nutzwertanalyse: Hinweise

- Der Vorteil der Nutzwertanalyse ist, dass mit dieser außer messbaren, z. B. monetären Kriterien, auch subjektive wie z. B. „Design“ bewertet werden können.

- Die konkrete Bewertung von Projekten / Projektalternativen kann entweder von Entscheidungsträgern, von Experten oder von einem Team getroffen werden. Letzteres hat Vorteile bei der Bewertung strittiger, subjektiver Kriterien.

- Sensitivitätsanalysen können die Robustheit des Ergebnisses absichern. Dabei wird geprüft, ob der Favorit auch leichter Variation der Gewichtungen standhält.

- Die Nutzwertanalyse wird sowohl in /PMA31/ als auch in /PMBOK6/ als eigenständige Methode genannt.

- Die Nutzwertanalyse kann auch mit Zielwerten arbeiten: Ein Zielwert gibt einen minimalen Wert für ein Kriterium vor, der nicht unterschritten werden darf (KO-Kriterium).

- Die Kriterien sollten sich nie überlappen, denn dies kann zu Verzerrungen und falschen Ergebnissen führen. Die Kriterien der Nutzwertanalyse sollten klar voneinander getrennt sein.

---

## Slide 13: Wirtschaftlichkeitsprüfung – Nutzwertanalyse: Beispiel

### Empfehlungen

- ~ 10 Kriterien
- ~ 5 Alternativen

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt eine Nutzwertanalyse, in der zwei Projektalternativen, „Projekt A“ und „Projekt B“, miteinander verglichen werden.
>
> Die dargestellte Tabelle enthält Kriterien beziehungsweise Ziele, deren Gewichtung sowie für jede Projektalternative eine Bewertung und den daraus berechneten Nutzwert.
>
> Farbige Markierungen mit den Nummern 1 bis 4 verdeutlichen die Schritte der Nutzwertanalyse.
>
> Rote gestrichelte Umrandung: Kriterien und Gewichtung.
>
> Gelbe gestrichelte Umrandungen und Pfeile: Bewertungen der einzelnen Projektalternativen.
>
> Violette gestrichelte Umrandungen und Pfeile: Berechnung der gewichteten Nutzwerte.
>
> Grüne Pfeile: Vergleich der Gesamtnutzwerte.

### Beispielrechnung

| Kriterium / Ziel | Gewicht (G) | Projekt A: Bewertung (B) | Projekt A: Nutzwert (G*B) | Projekt B: Bewertung (B) | Projekt B: Nutzwert (G*B) |
|---|---:|---:|---:|---:|---:|
| Kosten | 5 | 3 | 15 | 8 | 40 |
| Dauer | 10 | 6 | 60 | 3 | 30 |
| … | … | … | … | … | … |
| **Gesamtnutzwert** | **100 %** | - | **400** | - | **360** |

### Vorgehen

Die Nummerierung 1 bis 4 in der Originalgrafik lässt sich wie folgt in Textform rekonstruieren:

1. Kriterien beziehungsweise Ziele definieren und gewichten.
2. Projektalternativen hinsichtlich der einzelnen Kriterien bewerten.
3. Gewichtete Nutzwerte durch Multiplikation von Gewicht und Bewertung berechnen.
4. Gesamtnutzwerte ermitteln und die Projektalternativen miteinander vergleichen.

### Formeln

Die in der Tabelle verwendete Berechnungslogik lautet:

**Gewichteter Nutzwert eines Kriteriums:**

$$
N = G \cdot B
$$

Dabei gilt:

- $N$: Nutzwert
- $G$: Gewicht
- $B$: Bewertung

**Gesamtnutzwert einer Alternative:**

$$
N_{\mathrm{gesamt}} = \sum_{i=1}^{n} G_i \cdot B_i
$$

**Summe der Gewichte:**

$$
\sum_{i=1}^{n} G_i = 100\,\%
$$

Die Summenformeln sind eine mathematische Explizitmachung der in der Originaltabelle dargestellten Berechnungslogik.

### Berechnung der dargestellten Einzelwerte

#### Projekt A

Kriterium Kosten:

$$
5 \cdot 3 = 15
$$

Kriterium Dauer:

$$
10 \cdot 6 = 60
$$

Gesamtnutzwert laut Originalgrafik:

$$
N_A = 400
$$

#### Projekt B

Kriterium Kosten:

$$
5 \cdot 8 = 40
$$

Kriterium Dauer:

$$
10 \cdot 3 = 30
$$

Gesamtnutzwert laut Originalgrafik:

$$
N_B = 360
$$

Die weiteren Kriterien und Einzelbewertungen sind in der Originalgrafik durch Auslassungspunkte dargestellt. Die Gesamtnutzwerte können daher nicht ausschließlich aus den beiden sichtbaren Kriterien nachgerechnet werden.

### Prozessdarstellung der Nutzwertanalyse

```mermaid
flowchart TD
    A["1. Kriterien definieren<br/>und gewichten"]

    B["2. Alternativen bewerten"]

    subgraph ALT["Projektalternativen"]
        direction LR

        PA["Projekt A"]
        PB["Projekt B"]
    end

    NA["3. Gewichtete Nutzwerte berechnen<br/>G × B"]
    NB["3. Gewichtete Nutzwerte berechnen<br/>G × B"]

    SA["Gesamtnutzwert<br/>Projekt A: 400"]
    SB["Gesamtnutzwert<br/>Projekt B: 360"]

    V["4. Gesamtnutzwerte vergleichen"]

    A --> B

    B --> PA
    B --> PB

    PA --> NA --> SA
    PB --> NB --> SB

    SA --> V
    SB --> V

    classDef criteria fill:#f8d7da,stroke:#bb4444,color:#222
    classDef rating fill:#fff3bd,stroke:#b6a44d,color:#222
    classDef calculation fill:#e5ddf0,stroke:#8b6aa5,color:#222
    classDef result fill:#dcefdc,stroke:#548454,color:#222
    classDef alternative fill:#d6e3f0,stroke:#42668c,color:#222

    class A criteria
    class B rating
    class PA,PB alternative
    class NA,NB calculation
    class SA,SB,V result
```

---

## Slide 14: Monetäre Methoden – Überblick

- ROI
- NPV
- IRR
- Payback Period

---

## Slide 15: Umgang mit Unsicherheit

- Szenarioanalyse
- Sensitivität
- Monte-Carlo
- Decision Trees
- Risikobudgets
- Real Options

---

## Slide 16: Von Wirtschaftlichkeit zu Nutzenrealisierung

- Benefits Register
- Outcome Chain
- KPI-Monitoring
- Post-Implementation Review

---

<!--
End of document: P04-Wirtschaftlichkeitspruefung.md

Conversion status:
- All 16 slide positions are preserved.
- Source version: P04-Wirtschaftlichkeitspruefung(1).pdf.
- Lecturer names, institutional references, institutional logos and corresponding footers have been omitted.
- Slide 8 remains incomplete because its content beyond the title could not be retrieved, including after a separate retrieval attempt.
- Rendered page images were unavailable for slides 2, 3, 5, 7, 11, 12, 14, 15 and 16. Their accessible PDF text was transcribed.
- Slide 9: The duplicate numbering of section 7 in the original Pitch Deck infographic has been retained.
- Slide 10: The original distinction between Awareness in the infographic and Attention in the accompanying text has been retained.
- Slide 13: All visible numerical values have been preserved. The mathematical formulas supplement the calculation logic explicitly shown in the original table.
- No missing numerical values or additional evaluation criteria have been invented.
- Slides 14–16 contain only the listed terms in the accessible source text. Definitions and explanations have deliberately not been added.
- Mermaid diagrams reconstruct or supplement the structure of the original material.
- Mermaid layouts do not necessarily reproduce the exact geometry of the original diagrams.
- Original German and English content has been preserved.
- Minor punctuation, capitalization and line-break normalization has been applied.
- Source URLs have been transcribed as printed, without external verification.
- Original technical and methodological statements have not been independently fact-checked.
-->
