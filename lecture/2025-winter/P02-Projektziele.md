# P02 – Projektziele

---

## Slide 1: Angewandtes Projektmanagement

02-Projektziele

---

## Slide 2: 02. Projektziele

- Projektziele (Definition + Bedeutung)
- Zeitliche Einordnung der Zielentwicklung
- Zielformulierung (SMART-Kriterien, Methoden zur Erfassung)
- Checkliste (Projektziele)
- Fragen zum Kapitel

---

## Slide 3: Projektziele – Bedeutung

Nach Studien sind „unklare Anforderungen und Projektziele“ eine der häufigsten Ursachen für das Scheitern von Projekten.

Klare Projektziele:

- Bilden die Grundlage einer guten Planung
- Dienen als Gradmesser für Erfolg und Misserfolg
- Enthalten die Basis des Projektcontrollings

Daher gilt für die Projektziele (= angestrebte Projektergebnisse):

- Müssen schriftlich festgelegt werden
- Müssen messbar oder überprüfbar sein
- Sollten positiv und wohlgeformt beschrieben werden (siehe spätere Folie)
- Umfassen mindestens die Aspekte Ergebnis, Aufwand und Zeit (aus dem magischen Dreieck)
- Sollten unbedingt die Zufriedenheit der Stakeholder berücksichtigen
- Werden vor dem „eigentlichen Projektstart“ ermittelt

---

## Slide 4: Projektziele – Definition

Nach /DIN69901/ ist das Projektziel (engl. project goal / objective) die „Gesamtheit von Einzelzielen, die durch das Projekt erreicht werden.“

„Ziele sollten nicht mit Wünschen verwechselt werden!“

Nach PMI /PMBOK6/ wird das Projektziel teilweise dem Projektumfang (engl. project scope) gleichgesetzt.

Manchmal wird nicht zwischen Anforderungen und Zielen unterschieden. Man kann aber feststellen: Ziele sind den Anforderungen übergeordnet und entsprechend weniger konkret.

---

## Slide 5: Output vs. Outcome (Ergebnis)

Jedes Ziel beschreibt das Ergebnis (also das Gesamtziel) und nicht den Output (Teilziel).

**Output** = Was wurde produziert (z. B. ein Feature)

**Outcome / Ergebnis** = Was wurde erreicht (z. B. Nutzerverhalten verändert)

### Beispiel 1

Beste App auf dem Markt entwickeln.

- Output (Teilziel): Erstellung eines ansprechenden Symbols für die App
- Ergebnis (Gesamtziel): Mehr Installationen der App

### Beispiel 2

Ein IT-Team entwickelt ein Feature zur vereinfachten Anmeldung.

- Output: Feature ist live.
- Ergebnis: 40 % mehr Nutzer registrieren sich erfolgreich.

Das Ziel war also nicht das Feature selbst, sondern die Verhaltensänderung der Nutzer.

```mermaid
flowchart LR
    subgraph B1["Beispiel 1"]
        O1["Output<br/>Ansprechendes App-Symbol"]
        E1["Outcome<br/>Mehr Installationen der App"]
        O1 --> E1
    end

    subgraph B2["Beispiel 2"]
        O2["Output<br/>Feature zur vereinfachten Anmeldung ist live"]
        E2["Outcome<br/>40 % mehr erfolgreiche Registrierungen"]
        O2 --> E2
    end

    classDef output fill:#e5edf5,stroke:#42668c,color:#222
    classDef outcome fill:#dcefdc,stroke:#548454,color:#222

    class O1,O2 output
    class E1,E2 outcome
```

---

## Slide 6: Projektziele – Kategorien

### Nach /PMA31/

- Inhalt
- Budget
- Termin

### Vergleich zu „Triple Constraint“

> **[Visual / Diagram Content]:**
>
> Das magische Dreieck stellt die drei Dimensionen Leistung, Aufwand und Zeit gegenüber:
>
> - Leistung, Ergebnis (Qualität, Umfang)
> - Aufwand (Kosten)
> - Zeit (Termin)
>
> Leistung und Ergebnis sind blau, Aufwand und Kosten orange sowie Zeit und Termin gelb hinterlegt.

```mermaid
flowchart TD
    L["Leistung, Ergebnis<br/>Qualität, Umfang"]
    A["Aufwand<br/>Kosten"]
    Z["Zeit<br/>Termin"]

    L --- A
    L --- Z
    A --- Z

    style L fill:#d6eaf8,stroke:#42668c,color:#222
    style A fill:#f9ddc9,stroke:#bf8755,color:#222
    style Z fill:#fff3bd,stroke:#b6a44d,color:#222
```

### Kategorien von Projektzielen

- **Geschäfts-/Unternehmensziele**
  - Umsatz
  - Ergebnis (wirtschaftlich)
  - Marktanteile
  - Kundenzufriedenheit

- **Prozess-/Abwicklungsziele**
  - Termin
  - Zeit

- **Sachziele**
  - Funktion
  - Leistung
  - Qualität
  - Eigenschaften

- **Teamziele**
  - Kommunikation
  - Informationsfluss
  - Zusammenarbeit

- **Rand-/Rahmenbedingungen**
  - Einflussfaktoren von außen
  - Kapazität
  - Gesetze
  - Normen
  - Vorgaben

### Außerdem unterschieden nach

- Muss-Ziele
- Soll-Ziele
- Kann-Ziele
- (Nicht-Ziele)

> **[Visual / Diagram Content]:**
>
> Die eingebettete Tabelle enthält Leitfragen zur Ermittlung von Sachzielen, Abwicklungszielen sowie Rahmen- und Randbedingungen.

#### Sachziele können Sie folgendermaßen erfragen

- Was genau soll das Produkt/das Ergebnis können?
- Was muss das Produkt/das Ergebnis unbedingt können?
- Was muss es nicht unbedingt können, wünschen Sie sich aber?
- Was genau machen Sie mit dem Produkt/dem Ergebnis?
- Wozu soll das Produkt/das Ergebnis dienen?
- Wer soll das Produkt/die Anlage/das Ergebnis benutzen?

#### Nach Abwicklungszielen fragen Sie z. B.

- Wann soll das Produkt/das Ergebnis fertig sein?
- Welchen Preis stellen Sie sich vor?

#### Nach Rahmen- und Randbedingungen fragen Sie z. B.

- Müssen (gesetzliche, gesellschaftliche usw.) Rahmen- bzw. Randbedingungen beachtet werden?
- Welche Erfahrungen haben Sie/hat der Anwender bereits auf diesem Gebiet?
- Was möchten Sie auf jeden Fall vermeiden?
- Was soll unbedingt erhalten bleiben?

---

## Slide 7: Was ist ein Projekt? – Projektziele

> **[Visual / Diagram Content]:**
>
> Die Grafik stellt Unternehmensziele, Sachziele und Abwicklungsziele in Form eines Dreiecks dar. Die drei Kategorien bilden die Eckpunkte des Dreiecks.
>
> Gestrichelte Linien verbinden die Eckpunkte mit einem gemeinsamen Mittelpunkt.

### Unternehmensziele

- Erwartungen an das Projekt
- Gewinnmarge
- Ressourcennutzung
- Stückzahlen
- Marktstrategie

### Sachziele

- Funktion
- Leistung
- Qualität
- Eigenschaften

### Abwicklungsziele

- Termine
- Aufwand / Kosten
- Transparenz
- Ablauf
- Ressourceneinsatz

```mermaid
flowchart TD
    U["Unternehmensziele<br/>Erwartungen an das Projekt<br/>Gewinnmarge<br/>Ressourcennutzung<br/>Stückzahlen<br/>Marktstrategie"]

    S["Sachziele<br/>Funktion<br/>Leistung<br/>Qualität<br/>Eigenschaften"]

    A["Abwicklungsziele<br/>Termine<br/>Aufwand / Kosten<br/>Transparenz<br/>Ablauf<br/>Ressourceneinsatz"]

    U --- S
    U --- A
    S --- A

    style U fill:#f9ddc9,stroke:#bf8755,color:#222
    style S fill:#d6eaf8,stroke:#42668c,color:#222
    style A fill:#fff3bd,stroke:#b6a44d,color:#222
```

### Aufgabenstellung innerhalb der Grafik

Vergleiche diese ZIELKATEGORIEN mit dem „magischen Dreieck des PM“ in der vorherigen Folie!

---

## Slide 8: Projektziele – Kategorien

Außerdem unterschieden nach:

- Muss-Ziele
- Soll-Ziele
- Kann-Ziele
- (Nicht-Ziele)

> **[Visual / Diagram Content]:**
>
> Tabellarische Gegenüberstellung von Muss-, Soll- und Kann-Zielen einschließlich Erläuterungen, typischer Beispiele und Anmerkungen.

| Zielart | Erläuterung | (Typische) Beispiele | Anmerkungen |
|---|---|---|---|
| Muss-Ziel | Diese Ziele müssen im Laufe des Projekts erreicht werden, ansonsten gilt das Projekt als gescheitert. | Budget-Vorgaben, technische Vorgaben | Muss-Ziele schränken (mögliche) Lösungen ein und sollten nur sparsam verwendet werden. |
| Soll-Ziel | Diese Ziele sollten weitestgehend erreicht werden, denn sie tragen zur Erhöhung der Zufriedenheit bei. Werden diese Ziele im Laufe des Projekts nicht erreicht, so ist das Projekt dennoch nicht gescheitert. | Features und Leistungsvorgaben | Aus Soll-Zielen können im Laufe des Projekts Muss-Ziele werden. Daher ist eine explizite Priorisierung sinnvoll. |
| Kann-Ziel | Es ist wünschenswert, diese Ziele ebenfalls zu erreichen. Die Nichterreichung hat jedoch keine Auswirkung auf die Bewertung des Projekterfolgs. | Optische Gestaltung, Kommunikation | Wenn Kann-Ziele „nichts kosten“, so werden sie oftmals im Laufe des Projekts mit umgesetzt. |

---

## Slide 9: Projektziele

> **[Visual / Diagram Content]:**
>
> Die Tabelle stellt Unternehmensziele, Kundenziele und Projektziele hinsichtlich ihrer Herkunft, Dokumentation, Verantwortlichkeiten und zeitlichen Verfügbarkeit gegenüber.
>
> Die Spalte „Projektziele“ ist durch eine rote gestrichelte Umrandung hervorgehoben.

| Frage | Unternehmensziele | Kundenziele (bei externen Kunden) | Projektziele |
|---|---|---|---|
| Woher kommen sie? | Werden übergreifend beschrieben | Werden vom Kunden vorgegeben | Werden für das Projekt ermittelt |
| Worin werden sie beschrieben? | Allgemeine Rahmenvorgaben | Lastenheft / Leistungsbeschreibung | Zieldokumente |
| Wer ist für die Erstellung / Ermittlung verantwortlich? | Unternehmens-Management | Kunde / Vorprojektmanager | Vorprojektmanager |
| Wann stehen sie zur Verfügung? | Sehr frühzeitig (vor der Initiierung) | Frühzeitig (vor der Angebotsabgabe) | Vor dem Projektstart / zur Erstellung des Projektauftrags |

---

## Slide 10: Projektziele – im Unternehmenskontext

> **[Visual / Diagram Content]:**
>
> Eine fünfstufige Pyramide stellt die hierarchische Beziehung zwischen Vision, Mission, Strategie, Unternehmenszielen und Projektzielen dar.
>
> Die Pyramide ist von oben nach unten wie folgt beschriftet:

| Ebene | Leitfrage |
|---|---|
| Vision | Wo geht es hin / Was wollen wir sein? |
| Mission | Warum gibt es uns? (Unternehmenszweck) |
| Strategie | Was wollen wir langfristig erreichen? |
| Unternehmensziele | Was wollen wir erreichen? |
| Projektziele | Was wollen wir im Projekt erreichen? |

```mermaid
flowchart TD
    V["Vision<br/>Wo geht es hin?<br/>Was wollen wir sein?"]
    M["Mission<br/>Warum gibt es uns?<br/>Unternehmenszweck"]
    S["Strategie<br/>Was wollen wir langfristig erreichen?"]
    U["Unternehmensziele<br/>Was wollen wir erreichen?"]
    P["Projektziele<br/>Was wollen wir im Projekt erreichen?"]

    V --- M
    M --- S
    S --- U
    U --- P

    classDef level fill:#d6e3f0,stroke:#42668c,color:#222

    class V,M,S,U,P level
```

---

## Slide 11: Projektziele – im Unternehmenskontext

> **[Visual / Diagram Content]:**
>
> Die Abbildung stellt die Beziehungen zwischen Unternehmensvision, Projektvision, Produktvision und den daraus abgeleiteten Zielen und Anforderungen dar.
>
> Die Grafik ist in drei Spalten unterteilt:
>
> - Unternehmen
> - Projekt
> - Produkt
>
> Die Bereiche Projekt und Produkt sind durch eine rote gestrichelte Umrandung mit der Beschriftung „Hier im Fokus“ hervorgehoben.

### Unternehmen

- Leitbild
  - Mission
  - Vision
- Strategie
- Ziele
- Aufgaben

### Projekt

- Projektvision
- Projektziele
- Anforderungen

### Produkt

- Produktvision
- Produktziele
- Anforderungen

### Dargestellte Beziehungen

- Mission führt zur Vision.
- Vision führt zur Strategie.
- Strategie führt zu Unternehmenszielen.
- Unternehmensziele führen zu Aufgaben.
- Die Unternehmensvision führt zur Projektvision.
- Die Projektvision führt zu Projektzielen.
- Projektziele führen zu Anforderungen.
- Die Projektvision führt zur Produktvision.
- Die Produktvision führt zu Produktzielen.
- Produktziele führen zu Anforderungen.

```mermaid
flowchart LR
    subgraph U["Unternehmen"]
        direction TB

        subgraph L["Leitbild"]
            direction TB
            M["Mission"]
            V["Vision"]

            M --> V
        end

        S["Strategie"]
        Z["Ziele"]
        A["Aufgaben"]

        V --> S --> Z --> A
    end

    subgraph F["Hier im Fokus"]
        direction LR

        subgraph PJ["Projekt"]
            direction TB
            PV["Projektvision"]
            PZ["Projektziele"]
            PA["Anforderungen"]

            PV --> PZ --> PA
        end

        subgraph PD["Produkt"]
            direction TB
            DV["Produktvision"]
            DZ["Produktziele"]
            DA["Anforderungen"]

            DV --> DZ --> DA
        end

        PV --> DV
    end

    V --> PV

    classDef item fill:#d6e3f0,stroke:#42668c,color:#222

    class M,V,S,Z,A,PV,PZ,PA,DV,DZ,DA item

    style F fill:#ffffff,stroke:#cc3333,stroke-dasharray:5 5
    style L fill:#ffffff,stroke:#888888,stroke-dasharray:5 5
```

---

## Slide 12: Projektziele – Zeitliche Einordnung der Zielentwicklung

Üblicherweise werden aus Ideen (und Visionen) nach und nach Projektziele, die dann in Projekte(n) umgesetzt werden.

Hierzu werden mehrere Prozessstufen durchlaufen, an deren Ende jeweils entschieden wird, ob die nächste Prozessstufe begonnen werden soll oder ob an dieser Stelle das (Vor-)Projekt beendet / abgebrochen wird.

> **[Visual / Diagram Content]:**
>
> Die Grafik stellt die zeitliche Entwicklung von der Vision beziehungsweise Idee über das Vorprojekt bis zum eigentlichen Projekt dar.
>
> Drei zeitliche Bereiche werden unterschieden:
>
> **Sammlung & Bewertung**
>
> - Vision
> - Idee
>
> **Vorprojekt**
>
> - Umfeld-/Situationsanalyse
> - Stakeholderanalyse
> - Machbarkeits- und Wirtschaftlichkeitsbetrachtung
> - Zielentwicklung
> - Projektziele
> - Vorprojektantrag
>
> **Projekt**
>
> - Projektstart
> - Projektauftrag
> - Planung
>
> Rote Rauten kennzeichnen Entscheidungspunkte zwischen den Bereichen.
>
> Die Verbindung vom Vorprojektantrag zum Projektauftrag ist mit „Übertragung + Ergänzung“ beschriftet.
>
> Unterhalb der Grafik steht:
>
> „Das Ziel ist das vorweggenommene Ergebnis!“

```mermaid
flowchart LR
    subgraph S["Sammlung & Bewertung"]
        V(["Vision"])
        I(["Idee"])
    end

    G1{"Entscheidung"}

    subgraph VP["Vorprojekt"]
        direction TB

        U["Umfeld- / Situationsanalyse"]
        ST["Stakeholderanalyse"]
        W["Machbarkeits- und<br/>Wirtschaftlichkeitsbetrachtung"]
        ZE["Zielentwicklung"]
        Z["Projektziele"]
        VA["Vorprojektantrag"]

        ZE --> Z
    end

    G2{"Entscheidung"}

    subgraph P["Projekt"]
        direction TB
        PS["Projektstart"]
        PA["Projektauftrag"]
        PL["Planung"]

        PS --> PL
    end

    V --> G1
    I --> G1

    G1 --> Z
    Z --> G2
    G2 --> PS

    VA -.->|Übertragung + Ergänzung| PA

    classDef gate fill:#e94b4b,stroke:#aa2222,color:#ffffff
    classDef document fill:#bdd3e8,stroke:#42668c,color:#222

    class G1,G2 gate
    class VA,PA document
```

---

## Slide 13: Projektziele – im Verlauf und zum Abschluss des Projekts

> **[Visual / Diagram Content]:**
>
> Aus Projektzielen werden Anforderungen, die im Laufe des Projekts umgesetzt werden sollen. Mit Abschluss des Projekts sollte überprüft werden, inwieweit die Ziele durch das Projekt erfüllt wurden.
>
> Die Disziplin, die sich mit der fortlaufenden Überprüfung des umgesetzten Nutzens (und der Zielerreichung) im Projektmanagement beschäftigt, wird als Benefits Management bezeichnet.
>
> Ergänzende Beschriftung:
>
> „Teil des Programmmanagements“

### Beziehung zwischen Projektzielen und Projektergebnissen

Die Grafik enthält folgende Elemente:

- Projektziele
- Projektauftrag
- Das Projekt
- Projektabschlussbericht
- Projektergebnisse

Die Projektziele bilden die Grundlage des Projektauftrags. Über die Durchführung des Projekts und den Projektabschlussbericht werden die tatsächlich erreichten Projektergebnisse ermittelt.

Ein gestrichelter Pfeil mit einem Fragezeichen zwischen Projektzielen und Projektergebnissen symbolisiert die Überprüfung der Zielerreichung.

```mermaid
flowchart LR
    Z["Projektziele"]
    E["Projektergebnisse"]

    A["Projektauftrag"]
    P["Das Projekt"]
    B["Projektabschlussbericht"]

    Z --> A
    A --> P --> B
    B --> E

    Z -.->|?| E

    classDef target fill:#bdd3e8,stroke:#42668c,color:#222
    classDef process fill:#f8f8f2,stroke:#999999,color:#222

    class Z,E target
    class A,P,B process
```

---

## Slide 14: Projektziele – Zielentwicklungsprozess

> **[Visual / Diagram Content]:**
>
> Der Zielentwicklungsprozess mit seinen acht Einzelschritten ist hier dargestellt.
>
> Es müssen nicht immer alle Schritte durchlaufen werden; mehrere Schritte dürfen auch gleichzeitig durchgeführt werden.

### Acht Schritte des Zielentwicklungsprozesses

1. Zielideen sammeln
2. Zielhierarchie aufbauen
3. Priorisieren nach Muss-, Soll- und Kann-Zielen
4. Beeinflussung von Zielen / Zielkonflikte feststellen
5. Ziele messbar machen
6. Ziele zeitlich in das Projekt einordnen
7. Qualitätsprüfung durchführen
8. Zielkommunikation starten

```mermaid
flowchart TD
    A["1. Zielideen sammeln"]
    B["2. Zielhierarchie aufbauen"]
    C["3. Priorisieren nach<br/>Muss-, Soll- und Kann-Zielen"]
    D["4. Beeinflussung von Zielen /<br/>Zielkonflikte feststellen"]
    E["5. Ziele messbar machen"]
    F["6. Ziele zeitlich in<br/>das Projekt einordnen"]
    G["7. Qualitätsprüfung durchführen"]
    H["8. Zielkommunikation starten"]

    A --> B --> C --> D --> E --> F --> G --> H

    classDef step fill:#bdd3e8,stroke:#42668c,color:#222

    class A,B,C,D,E,F,G,H step
```

Die Zielentwicklung wird idealerweise von dem (Vor-)Projektmanager mit dem (Vor-)Projektteam und einigen Stakeholdern durchgeführt.

---

## Slide 15: Projektziele – Wohlgeformte Ziele

Wohlgeformte Ziele sind SMART:

- **Spezifisch konkret:** Ist das Ziel genau formuliert?
- **Messbar:** Kann ich objektiv erkennen, ob ich mein Ziel erreicht habe?
- **Aktiv beeinflussbar:** Kann die Zielerreichung von den Projektmitgliedern beeinflusst werden? (Anspruchsvoll, Attraktiv)
- **Realistisch:** Ist das Ziel anspruchsvoll, aber auch erreichbar?
- **Terminiert:** Sind die Termine klar festgelegt?

Die englische Beschreibung lautet: Simple, Measurable, Achievable, Realistic, Timeable.

Management Review 11/1981, George T. Doran: “There's a S.M.A.R.T. way to write management's goals and objectives”

Ziele sind lösungsfrei und sollten daher **ergebnis- und nicht aufgabenbezogen** formuliert werden!

Ziele sollten (explizit) priorisiert werden.

Durch die Messbarkeit der Ziele kann hier schon das Controlling ansetzen und die Erfolgsmessung starten.

---

## Slide 16: Projektziele – Messbarkeit: Ziel – Signal – Messgröße-Methode

> **[Visual / Diagram Content]:**
>
> Die Tabelle stellt die Beziehung zwischen einem Ziel, einem beobachtbaren Signal und einer konkreten Messgröße anhand dreier Beispiele dar.

| Ziel | Signal | Messgröße |
|---|---|---|
| Mehr App-Nutzung | Steigende DAU (Daily Active Users) | +20 % DAU in 3 Monaten |
| Höhere Kundenzufriedenheit | Positive Bewertungen | Ø 4,5 Sterne bei Google Play |
| Effizientere Prozesse | Weniger Support-Anfragen | −30 % Tickets pro Monat |

```mermaid
flowchart LR
    Z["Ziel"]
    S["Signal"]
    M["Messgröße"]

    Z --> S --> M

    classDef item fill:#d6e3f0,stroke:#42668c,color:#222

    class Z,S,M item
```

---

## Slide 17: Projektziele – Beispiel

Ein schönes Ziel ist:

„Ich möchte in Zukunft nicht mehr so faul sein.“

Das Ziel ist jedoch negativ formuliert und zugleich unspezifisch. Es gibt kein Messkriterium und keine Terminangabe. Folgende Einzelformulierungen helfen weiter:

- **Spezifisch:** Ich möchte regelmäßig laufen
- **Messbar:** 3 mal pro Woche, mindestens 30 Minuten
- **Angemessen:** Einem Lauftreff anschließen, einmal die 10 km schaffen
- **Realistisch:** Pro Woche 20 km; nicht jede Woche 100 km
- **Terminiert:** Nächste Woche beginnen, nächstes Jahr an einem Lauf-Wettbewerb teilnehmen

Eine bessere Zielformulierung wäre daher:

„Ich werde nächste Woche damit beginnen, 3 Mal pro Woche mindestens 30 Minuten zu laufen, um nächstes Jahr am Jedermann-Silvesterlauf teilnehmen zu können.“

---

## Slide 18: Projektziele – Zielformulierung

- Formulieren Sie Ihre Ziele positiv, denn diese wirken attraktiv.

  Beispiel: „Ich möchte gesund bleiben“ ist positiv formuliert, die Formulierung „Ich möchte nicht krank werden“ nicht.

- Formulieren Sie die Ziele so, als wäre der gewünschte Zustand bereits eingetreten. Verwenden Sie hierzu die Gegenwartsform.

  Beispiel: „Der neue Kühlschrank verbraucht nur 100 kWh Strom pro Jahr.“

- Arbeiten Sie ohne Vergleiche.

  Beispiel: Die Aussage „Das neue System soll besser sein als das alte“ ist schwer zu fassen. Besser: „Das neue System ermöglicht die Suche mit drei Tastenklicks.“

- Legen Sie Kriterien fest, an denen Sie die Zielerreichung messbar (oder überprüfbar) machen.

---

## Slide 19: Projektziele – Zielkatalog

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt eine leere Vorlage zur strukturierten Erfassung und Priorisierung von Projektzielen.
>
> Die Teilziele werden nach Muss-, Soll- und Kann-Zielen unterschieden. Für jedes Ziel können eine Priorität und entsprechende Messgrößen eingetragen werden.

| Teilziele | Beschreibung | Prio | Messgrößen |
|---|---|---|---|
| Muss | | | |
| Soll | | | |
| Kann | | | |

Prio z. B. 1-4, + / 0 / -, …

---

## Slide 20: Projektziele – Die Zielpyramide

> **[Visual / Diagram Content]:**
>
> [TRANSCRIPTION PENDING]
>
> The embedded visual on this slide could not be retrieved from the PDF rendering interface. Only the slide title was accessible. The original visual must be inspected before this slide can be completed.
>
> No inferred content has been substituted for the missing original.

---

## Slide 21: Projektziele – Das Zielkreuz

> **[Visual / Diagram Content]:**
>
> Das Zielkreuz dient zur Erfassung einzelner Ziele und ist besonders gut bei Workshops/Brainstorming einsetzbar.
>
> Typischerweise wird pro Ziel ein einzelnes Flipchart verwendet auf dem die entsprechenden Bereiche ausgefüllt werden.
>
> Die Zielart (Muss-, Soll- und Kann-Ziel) muss hier noch nicht festgelegt werden.

### Aufbau des Zielkreuzes

Die Grafik besteht aus einem Oval, das durch eine horizontale und eine vertikale Linie in vier Quadranten unterteilt ist. In der Mitte befindet sich ein Rechteck mit der Beschriftung „Ziel“.

| 1. Sinn und Zweck | 2. Endergebnis |
|---|---|
| Wozu machen wir das? | Was soll dabei (zum Projektende) herauskommen? |
| **4. Erfolgskriterien** | **3. Stakeholder** |
| Woran können wir das Ergebnis überprüfen/messen? | Für wen machen wir das? Wer ist betroffen? |

```mermaid
flowchart TB
    subgraph TOP[" "]
        direction LR
        A["1. Sinn und Zweck<br/>Wozu machen wir das?"]
        B["2. Endergebnis<br/>Was soll dabei zum Projektende herauskommen?"]
    end

    Z["Ziel"]

    subgraph BOTTOM[" "]
        direction LR
        D["4. Erfolgskriterien<br/>Woran können wir das Ergebnis überprüfen/messen?"]
        C["3. Stakeholder<br/>Für wen machen wir das?<br/>Wer ist betroffen?"]
    end

    A --- Z
    B --- Z
    Z --- D
    Z --- C

    classDef question fill:#ffffff,stroke:#42668c,color:#222
    classDef goal fill:#bdd3e8,stroke:#42668c,color:#222

    class A,B,C,D question
    class Z goal

    style TOP fill:transparent,stroke:transparent
    style BOTTOM fill:transparent,stroke:transparent
```

---

## Slide 22: Projektziele – Die Zieladressatenmatrix

> **[Visual / Diagram Content]:**
>
> [TRANSCRIPTION PENDING]
>
> The embedded visual on this slide could not be retrieved from the PDF rendering interface. Only the slide title was accessible. The original visual must be inspected before this slide can be completed.
>
> No inferred content has been substituted for the missing original.

---

## Slide 23: Projektziele – Zielbeziehungsmatrix

> **[Visual / Diagram Content]:**
>
> Mit der Zielbeziehungsmatrix werden konkurrierende (konfliktäre), neutrale und unterstützende Ziele visualisiert.
>
> Dazu wird eine Tabelle erstellt, in der am linken Rand (vertikal) und am oberen Rand (horizontal) die Ziele gelistet werden.
>
> In dieser Tabelle werden nun (im oberen rechten Dreieck) die
>
> - konfliktären Ziele rot,
> - die neutral zueinander stehenden Ziele gelb und
> - die sich unterstützenden/verstärkenden Ziele grün
>
> markiert.
>
> **Anmerkung:**
>
> Wenn man statt „Zielen“ Projekte einsetzt, erhält man eine Projektbeziehungsmatrix.

### Beispiel einer Zielbeziehungsmatrix

| | Ziel 1 | Ziel 2 | Ziel 3 | Ziel 4 | Ziel 5 | Ziel 6 |
|---|---|---|---|---|---|---|
| Ziel 1 | X | | 🔴 | | | 🟡 |
| Ziel 2 | · | X | | | 🟢 | |
| Ziel 3 | · | · | X | | | 🟡 |
| Ziel 4 | · | · | · | X | | |
| Ziel 5 | · | · | · | · | X | |
| Ziel 6 | · | · | · | · | · | X |

### Legende

| Farbe | Zielbeziehung |
|---|---|
| Rot | Konfliktär / konkurrierend |
| Gelb | Neutral |
| Grün | Unterstützend / verstärkend |

### Auswertung der dargestellten Matrix

| Zielbeziehung | Ziel 1 | Ziel 2 | Ziel 3 | Ziel 4 | Ziel 5 | Ziel 6 |
|---|---|---|---|---|---|---|
| Konflikt | | | 1 | | | |
| Neutral | | | | | | 2 |
| Unterstützend | | | | | 1 | |

### Visualisierung der Zielbeziehungen

```mermaid
flowchart LR
    Z1["Ziel 1"]
    Z2["Ziel 2"]
    Z3["Ziel 3"]
    Z4["Ziel 4"]
    Z5["Ziel 5"]
    Z6["Ziel 6"]

    Z1 ---|Konfliktär| Z3
    Z1 ---|Neutral| Z6
    Z2 ---|Unterstützend| Z5
    Z3 ---|Neutral| Z6

    linkStyle 0 stroke:#cc2222,stroke-width:3px
    linkStyle 1 stroke:#d4b500,stroke-width:3px
    linkStyle 2 stroke:#228844,stroke-width:3px
    linkStyle 3 stroke:#d4b500,stroke-width:3px
```

### Umgang mit Zielkonflikten

Tauchen in der Zielbeziehungsmatrix konfliktäre Ziele auf, so muss unbedingt gehandelt werden, denn dies bedeutet, dass diese Ziele nicht gleichzeitig erreicht werden können.

Mit konfliktären Zielen sollte das Projekt nicht begonnen werden: Startet man dennoch mit dem Projekt, so kann es sein, dass der Ziel-Konflikt erst zu einem sehr späten Zeitpunkt offensichtlich wird – die Konsequenzen sind dann umso gravierender.

Generell sollte man versuchen, die sich unterstützenden Ziele am schnellsten im Projektverlauf zu erreichen. Dies kann durch eine Umpriorisierung nach der Erstellung der Zielbeziehungsmatrix unterstützt werden.

---

## Slide 24: Projektziele – Welche Methode Wann?

> **[Visual / Diagram Content]:**
>
> Die Tabelle stellt verschiedene Werkzeuge und Methoden zur Zielentwicklung gegenüber. Ihre Anwendung wird in Abhängigkeit von der Projektgröße (XL, L, M, S) empfohlen.

| Werkzeug / Methode | Zweck | XL | L | M | S |
|---|---|:---:|:---:|:---:|:---:|
| Zielkreuz | Herausarbeiten aller Ziele | M | S | K | K |
| Zielpyramide | Herausarbeiten aller Ziele | M | S | K | - |
| Zielkatalog | Erfassen / Beschreiben aller Ziele | S | S | M | M |
| Zieladressatenmatrix | Beschreiben, welche Ziele für wen wichtig sind | M | S | S | S |
| Zielbeziehungsmatrix | Beschreiben, wie die Ziele zueinanderstehen | M | S | K | K |

### Legende

| Kürzel | Bedeutung |
|---|---|
| M | Muss |
| S | Soll |
| K | Kann |
| - | Eher nicht |

---

## Slide 25: Projektziele – Was tun bei unbekannten Zielen?

> **[Visual / Diagram Content]:**
>
> Die Grafik stellt drei unterschiedliche Lösungswege für ein Projekt mit unbekannten Zielen und deren jeweilige Konsequenzen dar.

### Problem

Ziele des Projekts sind unbekannt.

### Lösungsweg 1: Der übliche Weg

- Ziele interpretieren

Konsequenz:

- Zeitverlust durch häufige Korrekturen

### Lösungsweg 2: Der gefährliche Weg

- Augen zu und blind durch

Konsequenz:

- Hohes Risiko des Scheiterns

### Lösungsweg 3: Der mutige Weg

- Auftraggeber befragen

Konsequenz:

- Hohe Kundenzufriedenheit zum Projektende

```mermaid
flowchart TD
    P["Problem:<br/>Ziele des Projekts sind unbekannt"]

    L1["Lösungsweg 1:<br/>Der übliche Weg"]
    L2["Lösungsweg 2:<br/>Der gefährliche Weg"]
    L3["Lösungsweg 3:<br/>Der mutige Weg"]

    A1["Ziele interpretieren"]
    A2["Augen zu und blind durch"]
    A3["Auftraggeber befragen"]

    E1["Zeitverlust durch<br/>häufige Korrekturen"]
    E2["Hohes Risiko<br/>des Scheiterns"]
    E3["Hohe Kundenzufriedenheit<br/>zum Projektende"]

    P --> L1 --> A1 --> E1
    P --> L2 --> A2 --> E2
    P --> L3 --> A3 --> E3

    classDef header fill:#bdd3e8,stroke:#42668c,color:#222
    classDef action fill:#ffffff,stroke:#42668c,color:#222
    classDef caution fill:#fff3bd,stroke:#b6a44d,color:#222
    classDef negative fill:#f8d7da,stroke:#bb4444,color:#222
    classDef positive fill:#dcefdc,stroke:#548454,color:#222

    class P,L1,L2,L3 header
    class A1,A2,A3 action
    class E1 caution
    class E2 negative
    class E3 positive
```

---

## Slide 26: Projektziele – Checkliste

> **[Visual / Diagram Content]:**
>
> Die Checkliste enthält acht Fragen zur Überprüfung der Projektziele. Für jede Frage kann der Status „Ja“, „Nein“ oder „Offen“ angegeben werden. Zusätzlich können Maßnahmen dokumentiert werden.

| Frage | Ja | Nein | Offen | Maßnahmen |
|---|:---:|:---:|:---:|---|
| Herrscht Einigkeit zwischen Projektmanager, Projektteam und dem Projektsponsor bei den Projektzielen? | ☐ | ☐ | ☐ | |
| Ist der Bezug zu den Unternehmenszielen erkennbar? | ☐ | ☐ | ☐ | |
| Sind die Projektziele realistisch und tatsächlich erreichbar? | ☐ | ☐ | ☐ | |
| Sind die Projektziele vollständig, eindeutig und widerspruchsfrei beschrieben? | ☐ | ☐ | ☐ | |
| Sind alle Projektziele schriftlich erfasst? | ☐ | ☐ | ☐ | |
| Gibt es (grobe) Aufwandsabschätzungen für die einzelnen Projektziele? | ☐ | ☐ | ☐ | |
| Sind die Projektziele priorisiert? | ☐ | ☐ | ☐ | |
| Ist jedes Projektziel messbar, mindestens aber überprüfbar formuliert? | ☐ | ☐ | ☐ | |

---

## Slide 27: Ziele verfolgen in MS Planner

> **[Visual / Diagram Content]:**
>
> Die Folie zeigt einen Screenshot der Benutzeroberfläche von Microsoft Planner.
>
> Dargestellt ist die Zielansicht eines Projektplans mit der Möglichkeit, Ziele hinzuzufügen und Aufgaben durch einen Project Manager-Agenten generieren zu lassen.

### Sichtbare Beschriftungen der Benutzeroberfläche

**Anwendung:**

- Planner

**Seitennavigation:**

- Mein Tag
- Meine Aufgaben
- Meine Pläne
- Meine Portfolios
- Neuer Plan

**Projektplan:**

- Meine Pläne
- New-Team-Taskboard

**Funktionen:**

- Ziel hinzufügen
- Dateien hinzufügen

**Hinweistext:**

„Beschreiben Sie das Ziel Ihres Plans, und der Project Manager-Agent generiert Aufgaben für Sie.“

### Beschreibung des Screenshots

Die Zielansicht befindet sich im Hauptbereich der Anwendung. Die Schaltfläche „Ziel hinzufügen“ ermöglicht die Erfassung weiterer Projektziele.

Ein Eingabebereich mit einem Hinweis auf den Project Manager-Agenten unterstützt die Ableitung von Aufgaben aus einem beschriebenen Ziel.

Weitere grafische Elemente sind Navigationssymbole, Funktionssymbole und ein Symbol für den KI-Assistenten.

---

<!--
End of document: P02-Projektziele.md

Conversion status:
- All 27 slide positions are preserved.
- Slides 20 and 22 remain incomplete because their embedded visuals could not be retrieved.
- No missing source content has been invented.
- Rendered page images were unavailable for slides 2, 3, 4, 5, 15, 17 and 18; their accessible PDF text was transcribed.
- All lecturer names, institutional references, institutional logos and corresponding footers have been omitted.
- Original language and substantive methodological statements have been preserved.
- Minor punctuation and line-break normalization has been applied.
- Mermaid diagrams are structural reconstructions or supplementary visualizations of the source content.
- Mermaid layouts do not necessarily reproduce the exact geometry of the original diagrams.
- Unlabelled graphical elements are described where identifiable.
- Original technical and methodological statements have not been independently fact-checked.
-->
