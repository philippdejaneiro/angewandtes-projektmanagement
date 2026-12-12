# P03 – Stakeholdermanagement

---

## Slide 1: Angewandtes Projektmanagement

03-Stakeholdermanagement

---

## Slide 2: 03. Stakeholdermanagement

- Stakeholdermanagement (Definition, Beispiele, Aufgaben)
- Stakeholdererfassung und -analyse (Stakeholderliste, Stakeholder- oder Kraftfeldanalyse)
- Stakeholderbehandlung (Wirkungsanalyse, Klassifikation von Stakeholdern, Wunschliste)
- Methodensteckbrief Stakeholdermanagement
- Checkliste (Stakeholdermanagement)
- Fragen zum Kapitel

---

## Slide 3: Stakeholdermanagement – Definition

Ein Stakeholder (selten: Projektbeteiligter oder Interessensgruppe) ist eine Person, Personengruppe oder eine Organisation, …

- die aktiv am Projekt beteiligt ist oder durch den Projektverlauf oder das Projektergebnis beeinflusst wird und
- die gegebenenfalls den Projektverlauf oder das Projektergebnis beeinflussen kann.

„To have stake in = Interesse haben an“

Generell wird zwischen internen (d. h. in dem Unternehmen arbeitenden) und externen (= außerhalb des Unternehmens agierenden) Stakeholdern unterschieden.

> **[Visual / Diagram Content]:**
>
> Die Abbildung unterscheidet zwei Kategorien von Stakeholdern:
>
> - Interne Stakeholder
> - Externe Stakeholder
>
> Beide Kategorien werden mit drei Betrachtungsdimensionen verbunden:
>
> - Einstellung (Ziele, Interessen)
> - Betroffenheit
> - Einfluss (Macht)

```mermaid
flowchart TD
    I(["Interne Stakeholder"])
    E(["Externe Stakeholder"])

    A["Einstellung<br/>Ziele, Interessen"]
    B["Betroffenheit"]
    C["Einfluss<br/>Macht"]

    I --- A
    I --- B
    I --- C

    E --- A
    E --- B
    E --- C

    classDef stakeholder fill:#d6e3f0,stroke:#42668c,color:#222
    classDef dimension fill:#ffffff,stroke:#42668c,color:#222

    class I,E stakeholder
    class A,B,C dimension
```

---

## Slide 4: Stakeholdermanagement – Beispiele

### Definition nach DIN 69901

**Projektbeteiligte (engl. stakeholder):**

Gesamtheit aller Projektteilnehmer, -betroffenen und -interessierten, deren Interessen durch den Verlauf oder das Ergebnis des Projekts direkt oder indirekt berührt sind.

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt verschiedene Stakeholdergruppen in einer kreisförmigen Anordnung um ein zentrales Element mit der Beschriftung „Stakeholder ihr zentraler Anspruch“.
>
> Die Stakeholder werden durch unterschiedlich eingefärbte Kreise dargestellt. Bei ausgewählten Stakeholdern werden deren zentrale Ansprüche durch beschriftete Verbindungspfeile verdeutlicht.

### Dargestellte Stakeholder und zentrale Ansprüche

| Stakeholder | Zentraler Anspruch (sofern dargestellt) |
|---|---|
| Vertrieb | |
| Projektmanager | Guter Projektablauf |
| Auftraggeber (intern) | |
| Kunde(n) | Hohe Qualität |
| Lieferanten | |
| Behörden | Gesetzestreue |
| Konkurrenten | |
| Öffentlichkeit | |
| Banken | Sicherheit |
| Aktionäre | Gewinnmaximierung |
| Betriebsrat | |
| Andere Abteilungen | Keine Beeinflussung |
| Betroffene Abteilungen | |
| Mitarbeiter | Gutes Arbeitsklima |
| Geschäftsführung | Gewinnsteigerung |

```mermaid
flowchart TB
    Z(("Stakeholder<br/>ihr zentraler Anspruch"))

    subgraph INTERN["Orange dargestellte Stakeholder"]
        direction TB
        V(["Vertrieb"])
        PM(["Projektmanager"])
        AG(["Auftraggeber<br/>intern"])
        GF(["Geschäftsführung"])
        MA(["Mitarbeiter"])
        BA(["Betroffene Abteilungen"])
        AA(["Andere Abteilungen"])
        BR(["Betriebsrat"])
    end

    subgraph EXTERN["Weitere Stakeholder"]
        direction TB
        K(["Kunde(n)"])
        L(["Lieferanten"])
        BH(["Behörden"])
        KO(["Konkurrenten"])
        OE(["Öffentlichkeit"])
        B(["Banken"])
        AK(["Aktionäre"])
    end

    PM <-->|Guter Projektablauf| Z
    K <-->|Hohe Qualität| Z
    BH <-->|Gesetzestreue| Z
    B <-->|Sicherheit| Z
    AK <-->|Gewinnmaximierung| Z
    AA <-->|Keine Beeinflussung| Z
    MA <-->|Gutes Arbeitsklima| Z
    GF <-->|Gewinnsteigerung| Z

    classDef internal fill:#f9ddc9,stroke:#bf8755,color:#222
    classDef external fill:#d6e3f0,stroke:#42668c,color:#222
    classDef customer fill:#efd4d4,stroke:#a66a6a,color:#222
    classDef center fill:#e6efd4,stroke:#82945c,color:#222

    class V,PM,AG,GF,MA,BA,AA,BR internal
    class L,BH,KO,OE,B,AK external
    class K customer
    class Z center
```

---

## Slide 5: Stakeholdermanagement – Aufgaben (1/2)

Das Stakeholdermanagement beschäftigt sich mit …

- (Vorab-)Planung der Aktivitäten des Stakeholdermanagements (im konkreten Einzelprojekt)
- Identifikation der Stakeholder/Projektbeteiligten
- Analyse des Stakeholdereinflusses und der Stakeholderinteressen
- Erfassung und Bestimmung von:
  - Anforderungen der Stakeholder
  - erwartetem Verhalten der Stakeholder
- Ableitung von Konsequenzen und Maßnahmen für das Projekt
- Darstellung des Projekts gegenüber den Stakeholdern (Projektmarketing)
- aktiven Beeinflussung der Stakeholder
- Steuern und Überwachen der Stakeholder.

> **[Visual / Diagram Content]:**
>
> Ein vertikaler, nach unten gerichteter Pfeil mit der Beschriftung „Projektverlauf“ verdeutlicht die zeitliche Einordnung der Aufgaben.

```mermaid
flowchart TD
    A["Planung der Aktivitäten des Stakeholdermanagements"]
    B["Identifikation der Stakeholder"]
    C["Analyse von Einfluss und Interessen"]
    D["Erfassung der Anforderungen<br/>und des erwarteten Verhaltens"]
    E["Ableitung von Konsequenzen und Maßnahmen"]
    F["Projektmarketing"]
    G["Aktive Beeinflussung der Stakeholder"]
    H["Steuern und Überwachen der Stakeholder"]

    A --> B --> C --> D --> E --> F --> G --> H

    classDef step fill:#d6e3f0,stroke:#42668c,color:#222
    class A,B,C,D,E,F,G,H step
```

---

## Slide 6: Stakeholdermanagement – Aufgaben (2/2)

Die jeweiligen Stakeholder haben **Ziele**, die sie erreichen möchten. Diese müssen nicht unmittelbar mit den Zielen des Projekts übereinstimmen, sie können sogar auseinanderliegen.

Eine wesentliche Aufgabe des Stakeholdermanagements besteht nun darin, die Ziele des Projekts mit den Zielen der Stakeholder **in Übereinstimmung zu bringen**, und dies möglichst frühzeitig.

Nicht angeglichene oder abgestimmte Ziele können zu Konflikten führen; dies gilt es zu vermeiden.

---

## Slide 7: Stakeholdermanagement – Im Projektverlauf

Das Stakeholdermanagement ist nicht auf bestimmte Phasen oder zeitliche Abschnitte im Projekt beschränkt, jedoch findet ein Großteil der Aktivitäten vor dem eigentlichen Projektstart, in der Initialisierungs- und Definitionsphase, statt.

> **[Visual / Diagram Content]:**
>
> Die Grafik stellt Stakeholdermanagement als einen fortlaufenden Regelkreis dar, dem eine initiale Stakeholdermanagementplanung vorausgeht.
>
> Die Aktivitäten werden drei zeitlichen Bereichen zugeordnet:
>
> - Sehr früh: Bei der Projektinitialisierung
> - Früh: Vor Projektstart
> - Fortlaufend: Im Projekt

### Sehr früh: Bei der Projektinitialisierung

0. Stakeholdermanagementplanung

### Früh: Vor Projektstart

1. Stakeholderidentifikation
   - Stakeholderliste
2. Stakeholderanalyse
   - Kraftfeldanalyse
   - Wirkungsanalyse

### Fortlaufend: Im Projekt

3. Stakeholderbehandlung
   - Wunschliste
4. Stakeholdersteuerung

Die Schritte 1 bis 4 werden in der Grafik als Kreislauf dargestellt.

```mermaid
flowchart TD
    subgraph INITIAL["Sehr früh: Bei der Projektinitialisierung"]
        P["0. Stakeholdermanagementplanung"]
    end

    subgraph EARLY["Früh: Vor Projektstart"]
        I["1. Stakeholderidentifikation"]
        A["2. Stakeholderanalyse"]

        SL["Stakeholderliste"]
        KF["Kraftfeldanalyse"]
        WA["Wirkungsanalyse"]

        I -.- SL
        A -.- KF
        A -.- WA

        I --> A
    end

    subgraph ONGOING["Fortlaufend: Im Projekt"]
        B["3. Stakeholderbehandlung"]
        S["4. Stakeholdersteuerung"]

        WL["Wunschliste"]

        B -.- WL
        B --> S
    end

    P --> I
    A --> B
    S --> I

    classDef step fill:#bdd3e8,stroke:#42668c,color:#222
    classDef document fill:#e5e9f2,stroke:#7585a5,color:#222

    class P,I,A,B,S step
    class SL,KF,WA,WL document

    style INITIAL stroke:#cc3333,stroke-dasharray:5 5
    style EARLY stroke:#cc3333,stroke-dasharray:5 5
    style ONGOING stroke:#cc3333,stroke-dasharray:5 5
```

---

## Slide 8: Stakeholdererfassung und -analyse – Stakeholderliste

Zur systematischen Stakeholderidentifikation (und Vorab-Analyse) wird die Stakeholderliste benutzt. Sie kann folgenden Aufbau haben:

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt eine leere Vorlage zur Erfassung und ersten Analyse der Stakeholder. Die Vorlage enthält vier Spalten.

| Wer nimmt Einfluss auf das Projekt? Wer ist von ihm betroffen? | Welche Erwartungen bestehen an das Projekt? | Wie ist die Einstellung zum Projekt? | Wie stark ist der Einfluss der Person/Gruppe? |
|---|---|---|---|
| | | positiv +, neutral 0, negativ - | niedrig, mittel, hoch |
| | | | |
| | | | |

**Es werden in der Regel Rollen und nicht Personen benannt!**

Aus der Stakeholderliste kann recht einfach eine grafische Repräsentation abgeleitet werden. Diese wird als Stakeholder- oder Kraftfeldanalyse bezeichnet (siehe nächste Folie).

---

## Slide 9: Stakeholdererfassung und -analyse – Stakeholderanalyse

### Definition nach DIN 69901

**Stakeholderanalyse (engl. stakeholder analysis):**

Analyse der Projektbeteiligten hinsichtlich deren Einfluss auf das Projekt und deren Einstellung (positiv oder negativ) zum Projekt.

> **[Visual / Diagram Content]:**
>
> Die Stakeholder-Matrix stellt die Projektbeteiligten in einem zweidimensionalen Koordinatensystem dar.
>
> Vertikale Achse: Einfluss
>
> - Oben: starker Einfluss
> - Unten: schwacher Einfluss
>
> Horizontale Achse: Einstellung
>
> - Links: gegen das Projekt
> - Rechts: für das Projekt
>
> Zusätzliche Beschriftungen:
>
> - Konflikte (links)
> - Unterstützung (rechts)
>
> Die Stakeholder werden als Kreise innerhalb der Matrix dargestellt. Ihre Position ergibt sich aus der Kombination von Einfluss und Einstellung zum Projekt.
>
> Es sind keine numerischen Achsenskalen angegeben.

### Positionen der dargestellten Stakeholder

| Stakeholder | Einfluss | Einstellung |
|---|---|---|
| Vorstand | Stark | Leicht negativ, nahe der vertikalen Achse |
| Kunden | Stark | Positiv |
| Vertrieb | Erhöht | Positiv |
| Banken | Eher schwach | Negativ |
| Betriebsrat | Eher schwach | Nahezu neutral, leicht positiv |
| Mitarbeiter | Eher schwach | Positiv |
| Behörden | Schwach | Negativ |
| Aktionäre | Schwach | Positiv |

Die nachfolgende Mermaid-Rekonstruktion verwendet qualitative Positionen auf einer exemplarischen Skala von 0 bis 1. Diese Zahlen sind keine Messwerte der Originalgrafik.

```mermaid
quadrantChart
    title Stakeholder-Matrix
    x-axis Gegen das Projekt --> Für das Projekt
    y-axis Schwacher Einfluss --> Starker Einfluss
    quadrant-1 Starker Einfluss / Unterstützung
    quadrant-2 Starker Einfluss / Konflikte
    quadrant-3 Schwacher Einfluss / Konflikte
    quadrant-4 Schwacher Einfluss / Unterstützung

    Vorstand: [0.43, 0.84]
    Kunden: [0.82, 0.84]
    Vertrieb: [0.65, 0.65]
    Banken: [0.27, 0.39]
    Betriebsrat: [0.54, 0.39]
    Mitarbeiter: [0.82, 0.34]
    Behörden: [0.21, 0.20]
    Aktionäre: [0.71, 0.15]
```

### Interpretation der Stakeholder-Matrix

Aus der Stakeholder-Matrix lässt sich eine (mögliche) Gesamtsituation des Projekts ableiten.

Folgende Ergebnisse kann eine Betrachtung auf „den ersten Blick“ liefern. Das Projekt ist bzgl. seiner Stakeholder …

- **„gut“:** Die wichtigsten Stakeholder sind für das Projekt, es gibt keine relevanten Stakeholder, die komplett bremsen.
- **„normal“:** Die Stakeholder sind „einigermaßen“ gleich verteilt. Es gibt Promotoren wie Bremser; die Befürworter und Mitläufer sind in etwa gleich häufig anzutreffen.
- **„schlecht“:** Die wichtigsten Stakeholder haben kein Interesse oder sind gegen das Projekt.

---

## Slide 10: Stakeholdererfassung und -analyse – Stakeholderanalyse

### Kraftfeldanalyse

Kraftfeldanalyse (engl. Force Field Analysis)

Analyse der Einflussfaktoren auf das Projekt (positiv oder negativ).

Die Kraftfeldanalyse wurde vom deutschen Sozialpsychologe Kurt Lewin im Jahr 1943 erfunden. Diese Methode dient dazu, fördernde und hemmende Faktoren in Prozessen zu analysieren und zu identifizieren.

> **[Visual / Diagram Content]:**
>
> Die Grafik zeigt eine englischsprachige Kraftfeldanalyse anhand eines Beispiels zur Modernisierung einer Fabrik.
>
> Im Mittelpunkt steht die geplante Veränderung:
>
> **Upgrade factory with new manufacturing equipment**
>
> Auf der linken Seite befinden sich die fördernden Faktoren:
>
> **Forces for Change**
>
> Auf der rechten Seite befinden sich die hemmenden Faktoren:
>
> **Forces Against Change**
>
> Die Stärke der Faktoren wird durch unterschiedlich lange Pfeile und eine Skala von 1 bis 4 dargestellt.
>
> Die Pfeile beider Seiten sind auf die geplante Veränderung ausgerichtet.

### Forces for Change

| Factor | Strength |
|---|---:|
| Customers want new products | 4 |
| Improved production speed | 3 |
| Reduced training time | 2 |
| Lower maintenance costs | 1 |
| **Total** | **10** |

### Forces Against Change

| Factor | Strength |
|---|---:|
| Loss of staff overtime | 4 |
| Staff fearful of new technology | 3 |
| Impact on environment | 1 |
| Cost | 2 |
| Disruption | 1 |
| **Total (as shown in the original diagram)** | **11** |

Die Einzelbeschriftungen und Pfeillängen sind aufgrund der verfügbaren Bildauflösung teilweise schwer lesbar. Die vorstehenden Einzelwerte sind daher als visuelle Rekonstruktion zu verstehen.

```mermaid
flowchart LR
    subgraph FOR["Forces for Change"]
        direction TB

        F1["Customers want new products"]
        F2["Improved production speed"]
        F3["Reduced training time"]
        F4["Lower maintenance costs"]

        FT["Total: 10"]
    end

    C["Upgrade factory with new<br/>manufacturing equipment"]

    subgraph AGAINST["Forces Against Change"]
        direction TB

        A1["Loss of staff overtime"]
        A2["Staff fearful of new technology"]
        A3["Impact on environment"]
        A4["Cost"]
        A5["Disruption"]

        AT["Total: 11"]
    end

    F1 --> C
    F2 --> C
    F3 --> C
    F4 --> C

    C <-- A1
    C <-- A2
    C <-- A3
    C <-- A4
    C <-- A5

    classDef force fill:#dddddd,stroke:#999999,color:#222
    classDef change fill:#0077b5,stroke:#005a8a,color:#ffffff
    classDef total fill:#0077b5,stroke:#005a8a,color:#ffffff

    class F1,F2,F3,F4,A1,A2,A3,A4,A5 force
    class C change
    class FT,AT total
```

---

## Slide 11: Stakeholdererfassung und -analyse – Erweiterte Stakeholderliste

> **[Visual / Diagram Content]:**
>
> Die erweiterte Stakeholderliste ergänzt die grundlegende Stakeholdererfassung um Befürchtungen, Betroffenheit, mögliche Konsequenzen und Maßnahmen.
>
> Die Grafik zeigt eine leere tabellarische Vorlage mit sieben Spalten.

| Wer nimmt Einfluss auf das Projekt oder ist davon betroffen? | Welche Erwartungen (+) und Befürchtungen (-) bestehen an das Projekt? | Wie ist die Einstellung zum Projekt? | Wie stark ist der Einfluss auf das Projekt? | Wie stark ist die Betroffenheit? | Welche Konsequenzen für das Projekt gibt es? | Welche Maßnahmen sind möglich? |
|---|---|---|---|---|---|---|
| | | negativ -, neutral 0, positiv + | gering -, mittel 0, stark + | gering -, mittel 0, stark + | | |
| | | | | | | |

**Spätestens hier sollte die Stakeholderliste nicht mehr öffentlich bearbeitet werden!**

---

## Slide 12: Stakeholdererfassung und -analyse – Stakeholderlandkarte

Stakeholder maps consist of three main characteristics:

1. Stakeholders
2. Prioritization in circles
3. Interconnection via relationships.

### Steps

1. Create a list of stakeholders.
2. Prioritize your stakeholders (categories e.g. essential, important, interesting).
3. Illustrate: the more important, the closer to the middle of the chart.
4. Sketch the value exchange (relationships) between stakeholders using arrows.
5. Take different perspectives.

> **[Visual / Diagram Content]:**
>
> Die Grafik zeigt eine Stakeholderlandkarte mit konzentrisch angeordneten Bereichen unterschiedlicher Priorität.
>
> Vier Stakeholder werden durch Piktogramme dargestellt:
>
> - Eine Person im oberen Bereich
> - Eine Person im Zentrum
> - Eine weitere Person rechts vom Zentrum
> - Ein Lieferfahrzeug im unteren Bereich
>
> Die zentrale Person ist durch Linien mit den anderen drei Stakeholdern verbunden.
>
> Die räumliche Nähe zum Mittelpunkt repräsentiert die Priorisierung der Stakeholder.
>
> Die Verbindungslinien stellen Beziehungen zwischen den Stakeholdern dar.

Die nachfolgende Mermaid-Darstellung bildet die Beziehungen strukturell nach. Die Bezeichnungen der Stakeholder dienen lediglich der Identifikation der nicht beschrifteten Piktogramme.

```mermaid
flowchart TB
    A(["Stakeholder 1"])
    B(["Zentraler Stakeholder"])
    C(["Stakeholder 2"])
    D(["Lieferant / Transport"])

    A --- B
    B --- C
    B --- D

    classDef central fill:#d6e3f0,stroke:#42668c,color:#222
    classDef person fill:#ffffff,stroke:#82945c,color:#222
    classDef transport fill:#fff3bd,stroke:#b6a44d,color:#222

    class B central
    class A,C person
    class D transport
```

**Quelle:** https://www.smaply.com/blog/stakeholdermaps

---

## Slide 13: Stakeholdererfassung und -analyse – Stakeholderlandkarte: Beispiel

> **[Visual / Diagram Content]:**
>
> Die Folie zeigt eine beispielhafte Stakeholderlandkarte.
>
> Mehrere farblich gruppierte Stakeholder und Organisationseinheiten sind über Verbindungslinien miteinander verbunden.
>
> Die zentralen Stakeholdergruppen werden durch ovale Elemente dargestellt. Weitere zugehörige Stakeholder werden als Rechtecke um diese zentralen Elemente angeordnet.
>
> Vier farbliche Gruppen sind erkennbar:
>
> - Rot
> - Grau
> - Blau
> - Grün
>
> Die zentralen roten, grauen und blauen Elemente sind durch eine breite graue kreisförmige Verbindung miteinander verknüpft.
>
> Das grüne zentrale Element befindet sich unterhalb der anderen Gruppen.
>
> Einzelne Beziehungen innerhalb und zwischen den Gruppen werden durch dünne Verbindungslinien dargestellt.
>
> Die eingebetteten Textbeschriftungen sind in der verfügbaren Bildauflösung nicht ausreichend lesbar. Eine zuverlässige vollständige Transkription der einzelnen Stakeholderbezeichnungen ist daher nicht möglich.
>
> [TRANSCRIPTION PENDING: ORIGINAL HIGH-RESOLUTION VISUAL REQUIRED]

### Schematische Rekonstruktion

Die folgende Mermaid-Grafik rekonstruiert ausschließlich die visuell erkennbare Gruppierung. Die Bezeichnungen sind technische Platzhalter und keine Transkription der Originalbeschriftungen.

```mermaid
flowchart TB
    subgraph RED["Rote Gruppe"]
        direction TB
        R0[" "]

        R1[" "]
        R2[" "]
        R3[" "]

        RC((" "))

        R0 --- R1
        R0 --- R3

        R1 --- RC
        R2 --- RC
        R3 --- RC
    end

    subgraph GREY["Graue Gruppe"]
        direction LR
        GC((" "))

        G1[" "]
        G2[" "]
        G3[" "]

        GC --- G1
        GC --- G2
        GC --- G3
    end

    subgraph BLUE["Blaue Gruppe"]
        direction LR
        B1[" "]
        B2[" "]
        B3[" "]

        BC((" "))

        B1 --- BC
        B2 --- BC
        B3 --- BC
    end

    subgraph GREEN["Grüne Gruppe"]
        direction TB
        VC((" "))

        V1[" "]
        V2[" "]

        VC --- V1
        VC --- V2
    end

    RC --- GC
    GC --- BC
    BC --- RC
    BC --- VC

    classDef red fill:#ce7772,stroke:#ad5555,color:#222
    classDef grey fill:#bbbbbb,stroke:#999999,color:#222
    classDef blue fill:#81a9cc,stroke:#537c9e,color:#222
    classDef green fill:#a3d8c5,stroke:#6daf99,color:#222

    class R0,R1,R2,R3,RC red
    class G1,G2,G3,GC grey
    class B1,B2,B3,BC blue
    class V1,V2,VC green
```

---

## Slide 14: Stakeholderbehandlung – Wirkungsanalyse

Die Wirkungsanalyse ist besonders für die internen Stakeholder interessant, um mögliche Widerstände und Motivationsfaktoren zu erkennen.

Problematisch ist der stark bewertende Charakter dieser Analyse. Zudem werden hierüber Einzelpersonen sehr detailliert beschrieben.

Generell sollten die Dokumente und Unterlagen zur Wirkungsanalyse nicht öffentlich zugänglich sein.

> **[Visual / Diagram Content]:**
>
> Die Grafik zeigt eine Vorlage zur individuellen Wirkungsanalyse.
>
> Für einen bestimmten Stakeholder wird untersucht, wie sich das Projekt auf verschiedene arbeitsbezogene und soziale Faktoren auswirkt.
>
> Erfasst werden sowohl die Art als auch die Stärke der jeweiligen Auswirkung.

### Individuelle Wirkungsanalyse

**Stakeholder (Rolle oder Name):**

| Wie wirkt sich das Projekt auf die folgenden Faktoren aus? | Art der Auswirkung | Stärke der Auswirkung |
|---|---|---|
| Bewertungsskala | negativ -, neutral 0, positiv + | gering -, mittel 0, stark + |
| Sicherheit des Arbeitsplatzes | | |
| Inhalt der Aufgaben | | |
| Kompetenzen | | |
| Verantwortung | | |
| Arbeitsbelastung | | |
| Gehalt | | |
| Aufstiegsmöglichkeiten | | |
| Soziale Kontakte | | |

---

## Slide 15: Stakeholderbehandlung – Wunschliste

Mit der Wunschliste werden die Wünsche einzelner Stakeholder festgehalten.

**Achtung:**

Die Wunschliste sollte nur eingesetzt werden, wenn die Wünsche (und Mängel) auch in die Projektzielliste eingearbeitet und später im Projekt auch umgesetzt werden können.

Erfasste Wünsche (= Anforderungen), die später ignoriert oder vergessen werden, sind kontraproduktiv.

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt eine ausgefüllte Wunschliste für ein Projekt zur Einführung beziehungsweise Verbesserung eines internen Asset Managements.
>
> Die Vorlage enthält allgemeine Projektinformationen, Angaben zum Stakeholder und eine Gegenüberstellung der Mängel der bisherigen Lösung mit den Wünschen an die neue Lösung.

### Projektinformationen

| Feld | Inhalt |
|---|---|
| Projekttitel und Beschreibung | Internes Asset Management |
| Projekt-ID | 04/15 |
| Projektmanager/-verantwortlicher | Markus Bode |
| Projektsponsor / Auftraggeber | Kaufmännischer Leiter A. Scherz |
| Wünsche und Mängel von | Franz K. Meyer |
| Abteilung / Funktion | Finanz- und Rechnungswesen |
| Personal-Nr. | 4931 |
| Erfasst durch | Markus Bode (-mb) |

### Mängel und Wünsche

| Lfde Nr. | Mängel der bisherigen Lösung: Leistungseinschränkungen? | Wünsche an die neue Lösung: Konkrete Lösungsvorschläge? |
|---:|---|---|
| 1 | Die Erfassung der Daten ist zu langsam | Die Eingabe der Asset-Nummern muss per Tastatur schnell gehen |
| 2 | Die generierten Berichte sind zu ungenau | Die Erfassung der Asset-Nummern geht direkt per Scanner |
| 3 | Die generierten Berichte müssen von Hand nachbearbeitet werden | Die Berichte liefern alle Attribute, die das Facility Management braucht |
| 4 | | |
| 5 | | |

### Dokumenteninformationen

| Feld | Inhalt |
|---|---|
| Datum | 08.03.2015 |
| Version | 0.10 |
| Sonstiges | - |

---

## Slide 16: Stakeholderbehandlung – Kategorisierung im Kontext der Umfeldanalyse

> **[Visual / Diagram Content]:**
>
> Die Grafik stellt die Projektumfeldanalyse als zweidimensionale Matrix dar.
>
> Die horizontale Dimension unterscheidet:
>
> - Intern
> - Extern
>
> Die vertikale Dimension unterscheidet:
>
> - Sachlich
> - Sozial
>
> Sachliche Einflussfaktoren werden durch eine blaue Umrandung mit der Beschriftung „Risikomanagement“ zusammengefasst.
>
> Soziale Einflussfaktoren werden durch eine rote Umrandung mit der Beschriftung „Stakeholdermanagement“ zusammengefasst.

### Projektumfeldanalyse

| Kategorie | Intern | Extern |
|---|---|---|
| Sachlich | Betriebsvereinbarung<br/>PM-Handbuch<br/>Richtlinien<br/>Umsatzentwicklung | Gesetze<br/>Normen und Standards<br/>RFCs (Request for Comments)<br/>Marktentwicklung |
| Sozial | Betriebsrat<br/>Beauftragter<br/>Vorstand, Abteilungsleiter<br/>Mitarbeiter (außerhalb des Projekts) | Auftraggeber (AG)<br/>Mitarbeiter der AG-Organisation<br/>Lieferanten<br/>Kunden |

### Zuordnung der Betrachtungsbereiche

| Betrachtungsbereich | Managementdisziplin |
|---|---|
| Sachliche Umfeldfaktoren | Risikomanagement |
| Soziale Umfeldfaktoren | Stakeholdermanagement |

```mermaid
flowchart TD
    U["Projektumfeldanalyse"]

    subgraph R["Risikomanagement"]
        direction LR

        SI["Sachlich / Intern<br/><br/>Betriebsvereinbarung<br/>PM-Handbuch<br/>Richtlinien<br/>Umsatzentwicklung"]

        SE["Sachlich / Extern<br/><br/>Gesetze<br/>Normen und Standards<br/>RFCs (Request for Comments)<br/>Marktentwicklung"]
    end

    subgraph S["Stakeholdermanagement"]
        direction LR

        SOI["Sozial / Intern<br/><br/>Betriebsrat<br/>Beauftragter<br/>Vorstand, Abteilungsleiter<br/>Mitarbeiter außerhalb des Projekts"]

        SOE["Sozial / Extern<br/><br/>Auftraggeber (AG)<br/>Mitarbeiter der AG-Organisation<br/>Lieferanten<br/>Kunden"]
    end

    U --> SI
    U --> SE
    U --> SOI
    U --> SOE

    classDef factor fill:#ffffff,stroke:#42668c,color:#222
    class SI,SE,SOI,SOE factor

    style R fill:#e5edf5,stroke:#42668c,stroke-width:3px
    style S fill:#f8e5e5,stroke:#cc3333,stroke-width:3px
```

---

## Slide 17: Stakeholderbehandlung – Überwachungs- und Steuerungsstrategien

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt eine Stakeholder-Matrix mit vier Quadranten.
>
> Die vertikale Achse beschreibt den Einfluss des Stakeholders.
>
> - Oben: stark
> - Unten: gering
>
> Die horizontale Achse beschreibt die Einstellung des Stakeholders zum Projekt.
>
> - Links: negativ
> - Rechts: positiv
>
> Jedem Quadranten wird eine spezifische Überwachungs- und Steuerungsstrategie zugeordnet.

| Einfluss | Negative Einstellung | Positive Einstellung |
|---|---|---|
| Stark | Zufriedenstellen | Eng managen |
| Gering | Überwachen | Auf dem Laufenden halten |

```mermaid
quadrantChart
    title Überwachungs- und Steuerungsstrategien
    x-axis Negative Einstellung --> Positive Einstellung
    y-axis Geringer Einfluss --> Starker Einfluss

    quadrant-1 Eng managen
    quadrant-2 Zufriedenstellen
    quadrant-3 Überwachen
    quadrant-4 Auf dem Laufenden halten
```

---

## Slide 18: Methodensteckbrief „Stakeholderidentifikation und -analyse“

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt einen Methodensteckbrief zur Stakeholderidentifikation und -analyse.
>
> Der Steckbrief beschreibt Zielsetzung, Verantwortlichkeiten, Einsatzzeitpunkt, Durchführung, benötigte Hilfsmittel, Beteiligte, Dauer, Ergebnisse sowie Stärken und Schwächen der Methode.

| Merkmal | Beschreibung |
|---|---|
| Ziel | Ermittlung aller (potenziell) Betroffenen und Beteiligten eines Projekts inklusive des Einflusses und der Einstellung zu einem Projekt(vorhaben); eventuell auch: Ableitung von Strategien |
| Verantwortlich | Projektverantwortlicher, Projektmanager |
| Typische Projektphase | Vor Projektstart, aber auch im laufenden Projekt |
| Durchführungsart | Workshop (Großgruppe), Kleingruppe oder Einzelperson |
| Benötigte Hilfsmittel | Einfacher Ansatz: Papier und Bleistift<br/>oder: SW-Tool (Matrix, Tabelle)<br/>Komplexer Ansatz: Flipchart und Metaplanwände |
| Beteiligte | Projektmanager, Projektmitarbeiter (und Andere) |
| Dauer | 2-3 Stunden (Minimum) |
| Ergebnis(se)/-dokumente | Stakeholderliste (Minimum) |
| Stärken | Hilft entscheidend bei der Projektdurchführung |
| Schwächen | Nur intern zu verwenden |

---

## Slide 19: Stakeholdermanagement – Checkliste: „Sind die Stakeholder passend erfasst?“

> **[Visual / Diagram Content]:**
>
> Die Checkliste enthält sieben Fragen zur Überprüfung der Vollständigkeit und Qualität des Stakeholdermanagements.
>
> Für jede Frage kann der Status „Ja“, „Nein“ oder „Offen“ angegeben werden. Zusätzlich können Maßnahmen dokumentiert werden.

| Frage | Ja | Nein | Offen | Maßnahmen |
|---|:---:|:---:|:---:|---|
| Wurden alle internen und externen Stakeholder erfasst? | ☐ | ☐ | ☐ | |
| Konnten die Erwartungen der Stakeholder an das Projekt ermittelt werden? | ☐ | ☐ | ☐ | |
| Konnten die Einstellungen der Stakeholder zum Projekt ermittelt werden? | ☐ | ☐ | ☐ | |
| Wurden Maßnahmen zur aktiven Beeinflussung der besonders kritischen Stakeholder festgelegt? | ☐ | ☐ | ☐ | |
| Bei Bedarf: Wurden Wirkungsanalysen und Mängel-/Wunschlisten erstellt? | ☐ | ☐ | ☐ | |
| Wurden die Ergebnisse der Stakeholderanalyse in die Kommunikationsmatrix und in das Risikoregister eingearbeitet? | ☐ | ☐ | ☐ | |
| Wurden Termine zur Überprüfung des Stakeholderverhaltens und -einflusses festgelegt? | ☐ | ☐ | ☐ | |

---

## Slide 20: Fragen zum Kapitel Stakeholdermanagement

1. Was sind Stakeholder?
2. Erklären Sie die Aufgaben des Stakeholdermanagements!
3. Welchen Einfluss haben Stakeholder auf den Projekterfolg?
4. Warum ist es (für Sie als Projektmanager) besonders wichtig, die Stakeholder vor Projektstart zu identifizieren?
5. Was ist der Unterschied zwischen Stakeholdermanagement und der Projektumfeldanalyse?

---

## Slide 21: Typische Fragen zur Stakeholderanalyse

Typische Fragen zur Stakeholderanalyse:

- Wer sind die wichtigsten Stakeholder?
- Wie beeinflussen sie das Projekt?
- Welche Interessen und Erwartungen haben sie?
- Wie kann ihr Buy-in erreicht werden?
- Welche Kommunikationswege sind sinnvoll?

---

## Slide 22: Stakeholdermanagement im Kontext

Stakeholdermanagement beeinflusst Risiko-, Qualitäts- und Change-Management:

- Frühzeitige Einbindung reduziert Projektrisiken.
- Gute Kommunikation fördert Qualität und Akzeptanz.
- Stakeholder sind entscheidend bei Änderungen im Projektverlauf.

```mermaid
flowchart TD
    S["Stakeholdermanagement"]

    R["Risikomanagement"]
    Q["Qualitätsmanagement"]
    C["Change-Management"]

    S -->|Frühzeitige Einbindung| R
    S -->|Gute Kommunikation| Q
    S -->|Einbindung bei Änderungen| C

    R --> RE["Reduzierte Projektrisiken"]
    Q --> QE["Qualität und Akzeptanz"]
    C --> CE["Umgang mit Änderungen<br/>im Projektverlauf"]

    classDef central fill:#bdd3e8,stroke:#42668c,color:#222
    classDef discipline fill:#e5edf5,stroke:#42668c,color:#222
    classDef result fill:#dcefdc,stroke:#548454,color:#222

    class S central
    class R,Q,C discipline
    class RE,QE,CE result
```

---

<!--
End of document: P03-Stakeholdermanagement.md

Conversion status:
- All 22 slide positions are preserved.
- The source version used was P03-Stakeholdermanagement(1).pdf.
- Lecturer names, institutional references, logos and corresponding footers have been omitted.
- Names appearing within the Asset Management example on slide 15 have been retained because they form part of the example document.
- Repeated decorative chapter navigation elements have been omitted. Their labels correspond to the chapter structure: Stakeholdermanagement, Stakeholdererfassung, Stakeholderbehandlung, Methodensteckbrief, Checkliste, Fragen.
- Slide 9: Mermaid coordinates are illustrative approximations of the original stakeholder positions.
- Slide 10: Individual force values and some labels require verification against the original high-resolution graphic.
- Slide 13: Full transcription of the embedded stakeholder map remains pending because its labels are illegible at the available resolution. The Mermaid reconstruction is schematic and does not claim to reproduce all original relationships.
- Slides 21 and 22 were transcribed from the accessible PDF text.
- Mermaid diagrams reconstruct or supplement the visual structure of the original slides.
- Original German and English content has been preserved.
- Minor punctuation, capitalization and line-break normalization has been applied.
- Original technical and methodological statements have not been independently fact-checked.
-->
