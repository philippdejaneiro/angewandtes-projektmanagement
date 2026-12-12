# P05 – Projektstrukturplan

---

## Slide 1: Angewandtes Projektmanagement

03-Projektstrukturplan

---

## Slide 2: 04. Projektstrukturplan

- Der Projektstrukturplan
  - Übersicht
  - Darstellung
  - Zentraler Plan
  - Beispiel 1-3
  - Anmerkungen
  - Vorgehen bei der Erstellung
  - Tipps
  - Übung
  - Checkliste
  - Fragen
- Die Arbeitspakete
  - Grundsätzliches
  - Beschreibung
  - Arbeitspaketformular
  - Schätzungen
  - Schätzklausur

---

## Slide 3: Der Projektstrukturplan (1/12) – Übersicht 1

Der Projektstrukturplan (PSP, engl. Work Breakdown Structure, WBS) unterteilt das Projekt in einzelne, hierarchische Teilpakete. Der Projektstrukturplan muss bei jedem Projekt erstellt werden.

### Definition nach DIN 69901

/DIN69901/ definiert den PSP wie folgt:

> „Der Projektstrukturplan ist eine vollständige, hierarchische Darstellung aller Elemente (Teilprojekte, Arbeitspakete) der Projektstruktur als Diagramm oder Liste.“

### Definition nach PMBOK 6

/PMBOK6/ stellt den PSP als zentrales Element des Projekts dar und verweist auf die Liefergegenstände:

Der Projektstrukturplan ist

> „eine an Liefergegenständen orientierte hierarchische Strukturierung der durch das Projektteam durchzuführenden Arbeit, um die Projektziele zu erfüllen und die erforderlichen Liefergegenstände zu erstellen. Er organisiert den gesamten Inhalt und Umfang des Projekts.“

---

## Slide 4: Der Projektstrukturplan (2/12) – Übersicht 2

Die Elemente des Projektstrukturplans sind:

- **Gesamtprojekt oder Gesamtpaket**
- **Teilprojekt oder Teilpaket (TP):** Noch weiter zu untergliedernde Aufgabe oder Phase
- **Arbeitspakete (AP):** Kleinste, im PSP nicht mehr unterteilbare Unteraufgabe oder Unteraktivität; AP können eigenverantwortlich durch organisatorische Einheiten bearbeitet werden; die Arbeitspakete definieren Liefergegenstände (engl. Deliverables), deren Erfüllung/Erreichung überprüft werden kann.

Es wird zwischen

- objektorientierten (auf den Gegenstand ausgerichtet)
- funktionsorientierten (auf die (Linien-)Tätigkeit ausgerichtet)
- phasenorientierten (auf die Projektphasen ausgerichtet)

PSP unterschieden (siehe nächste Folien).

Mischformen sowie Erweiterungen sind möglich.

---

## Slide 5: Der Projektstrukturplan (3/12) – Darstellung

Der PSP zeigt einen hierarchischen Aufbau, bei dem das **Gesamtprojekt** auf der obersten Ebene angeordnet wird, die **Teilprojekte** darunter und die **Arbeitspakete** auf der untersten Ebene.

Die einzelnen Elemente erhalten eindeutige Nummern.

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt einen hierarchischen Projektstrukturplan mit einem Gesamtprojekt, drei Teilprojekten und den jeweils zugeordneten Arbeitspaketen.
>
> Das Gesamtprojekt wird durch ein grün hinterlegtes Rechteck dargestellt. Teilprojekte und Arbeitspakete werden durch weiße Rechtecke dargestellt.
>
> Die hierarchischen Beziehungen werden durch Verbindungslinien ohne Pfeilspitzen dargestellt.
>
> Vollständige Beschriftungen der dargestellten Elemente:
>
> - Projekt
>   - Teilprojekt 1
>     - AP 1.1
>     - AP 1.2
>     - AP 1.3
>   - Teilprojekt 2
>     - AP 2.1
>     - AP 2.2
>     - AP 2.3
>     - AP 2.4
>     - …
>   - Teilprojekt 3
>     - AP 3.1
>     - AP 3.2
>     - …

```mermaid
flowchart TD
    P["Projekt"]

    P --- T1["Teilprojekt 1"]
    P --- T2["Teilprojekt 2"]
    P --- T3["Teilprojekt 3"]

    T1 --- A11["AP 1.1"]
    T1 --- A12["AP 1.2"]
    T1 --- A13["AP 1.3"]

    T2 --- A21["AP 2.1"]
    T2 --- A22["AP 2.2"]
    T2 --- A23["AP 2.3"]
    T2 --- A24["AP 2.4"]
    T2 --- A2X["…"]

    T3 --- A31["AP 3.1"]
    T3 --- A32["AP 3.2"]
    T3 --- A3X["…"]

    classDef project fill:#dce7c8,stroke:#777777,color:#222
    classDef element fill:#ffffff,stroke:#777777,color:#222

    class P project
    class T1,T2,T3,A11,A12,A13,A21,A22,A23,A24,A2X,A31,A32,A3X element
```

---

## Slide 6: Der Projektstrukturplan (4/12) – Beispiel 1

Dies ist ein **objektorientierter Projektstrukturplan**!

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt einen objektorientierten Projektstrukturplan für einen PC.
>
> Das Gesamtobjekt wird in drei Teilbereiche untergliedert: Hardware, Software und Aufstellort. Diese werden wiederum in einzelne Bestandteile unterteilt.
>
> Vollständige hierarchische Struktur:

- PC
  - 1 Hardware
    - 1.1 Gehäuse
    - 1.2 Netzteil
    - 1.3 Motherboard
    - 1.4 Grafikkarte
    - 1.5 Festplatte
  - 2 Software
    - 2.1 Betriebssystem
    - 2.2 Office-Paket
    - 2.3 Tools
    - 2.4 Kommun.-software
  - 3 Aufstellort
    - 3.1 Büro
    - 3.2 Schreibtisch

```mermaid
flowchart TD
    PC["PC"]

    PC --- HW["1 Hardware"]
    PC --- SW["2 Software"]
    PC --- LOC["3 Aufstellort"]

    HW --- H1["1.1 Gehäuse"]
    HW --- H2["1.2 Netzteil"]
    HW --- H3["1.3 Motherboard"]
    HW --- H4["1.4 Grafikkarte"]
    HW --- H5["1.5 Festplatte"]

    SW --- S1["2.1 Betriebssystem"]
    SW --- S2["2.2 Office-Paket"]
    SW --- S3["2.3 Tools"]
    SW --- S4["2.4 Kommun.-software"]

    LOC --- L1["3.1 Büro"]
    LOC --- L2["3.2 Schreibtisch"]

    classDef project fill:#dce7c8,stroke:#777777,color:#222
    classDef element fill:#ffffff,stroke:#777777,color:#222

    class PC project
    class HW,SW,LOC,H1,H2,H3,H4,H5,S1,S2,S3,S4,L1,L2 element
```

---

## Slide 7: Der Projektstrukturplan (5/12) – Beispiel 2

Dies ist ein **phasenorientierter Projektstrukturplan**!

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt einen phasenorientierten Projektstrukturplan für die Errichtung eines Wohngebäudes.
>
> Das Gesamtprojekt wird auf der ersten Gliederungsebene in die Phasen Planung, Realisierung und Betriebsaufnahme unterteilt.
>
> Die Ausführungsplanung wird zusätzlich auf einer weiteren Hierarchieebene untergliedert.
>
> Vollständige hierarchische Struktur:

- Errichtung eines Wohngebäudes
  - 1 Planung
    - 1.1 Entwurfsplanung
    - 1.2 Genehmigungsplanung
    - 1.3 Ausführungsplanung
      - 1.3.1 Rohbau
      - 1.3.2 Fenster
      - 1.3.3 Dach
      - 1.3.4 Sanitär
  - 2 Realisierung
    - 2.1 Ausführung
    - 2.2 Beschaffung
    - 2.3 Überwachung
    - 2.4 Abrechnung
  - 3 Betriebsaufnahme
    - 3.1 Bauabnahme
    - 3.2 Einzug

```mermaid
flowchart TD
    P["Errichtung eines Wohngebäudes"]

    P --- PL["1 Planung"]
    P --- RE["2 Realisierung"]
    P --- BE["3 Betriebsaufnahme"]

    PL --- PL1["1.1 Entwurfsplanung"]
    PL --- PL2["1.2 Genehmigungsplanung"]
    PL --- PL3["1.3 Ausführungsplanung"]

    PL3 --- PL31["1.3.1 Rohbau"]
    PL3 --- PL32["1.3.2 Fenster"]
    PL3 --- PL33["1.3.3 Dach"]
    PL3 --- PL34["1.3.4 Sanitär"]

    RE --- RE1["2.1 Ausführung"]
    RE --- RE2["2.2 Beschaffung"]
    RE --- RE3["2.3 Überwachung"]
    RE --- RE4["2.4 Abrechnung"]

    BE --- BE1["3.1 Bauabnahme"]
    BE --- BE2["3.2 Einzug"]

    classDef project fill:#dce7c8,stroke:#777777,color:#222
    classDef element fill:#ffffff,stroke:#777777,color:#222

    class P project
    class PL,RE,BE,PL1,PL2,PL3,PL31,PL32,PL33,PL34,RE1,RE2,RE3,RE4,BE1,BE2 element
```

---

## Slide 8: Der Projektstrukturplan (6/12) – Beispiel 3

> **[Visual / Diagram Content]:**
>
> Die Abbildung stellt vier verschiedene Gliederungsprinzipien eines Projektstrukturplans anhand desselben Projektgegenstands „Haus“ gegenüber.
>
> Die vier Projektstrukturpläne sind in einer Anordnung aus zwei Spalten und zwei Zeilen dargestellt:
>
> - Oben links: objektorientiert
> - Oben rechts: funktionsorientiert (= tätigkeitsorientiert)
> - Unten links: phasenorientiert
> - Unten rechts: gemischtorientiert

### Objektorientierter Projektstrukturplan

- Haus
  - Keller
  - Erdgeschoss
  - Dach

```mermaid
flowchart TD
    H["Haus"]

    H --- K["Keller"]
    H --- E["Erdgeschoss"]
    H --- D["Dach"]

    style H fill:#dce7c8,stroke:#777777,color:#222
```

### Funktionsorientierter (= tätigkeitsorientierter) Projektstrukturplan

- Haus
  - Erdarbeiten
  - Maurerarbeiten
  - Tischlerarbeiten

```mermaid
flowchart TD
    H["Haus"]

    H --- E["Erdarbeiten"]
    H --- M["Maurerarbeiten"]
    H --- T["Tischlerarbeiten"]

    style H fill:#dce7c8,stroke:#777777,color:#222
```

### Phasenorientierter Projektstrukturplan

- Haus
  - Planung
  - Ausführung
  - Abnahme

```mermaid
flowchart TD
    H["Haus"]

    H --- P["Planung"]
    H --- A["Ausführung"]
    H --- AB["Abnahme"]

    style H fill:#dce7c8,stroke:#777777,color:#222
```

### Gemischtorientierter Projektstrukturplan

- Haus
  - Planung
    - Entwurf
    - Statik
  - Ausführung
    - Keller
    - Dach

```mermaid
flowchart TD
    H["Haus"]

    H --- P["Planung"]
    H --- A["Ausführung"]

    P --- E["Entwurf"]
    P --- S["Statik"]

    A --- K["Keller"]
    A --- D["Dach"]

    style H fill:#dce7c8,stroke:#777777,color:#222
```

### Gegenüberstellung der Gliederungsprinzipien

Die folgende Tabelle fasst die vier dargestellten Beispiele strukturell zusammen.

| Gliederungsprinzip | Projektgegenstand | Erste Gliederungsebene | Weitere Gliederungsebene |
|---|---|---|---|
| Objektorientiert | Haus | Keller, Erdgeschoss, Dach | |
| Funktionsorientiert | Haus | Erdarbeiten, Maurerarbeiten, Tischlerarbeiten | |
| Phasenorientiert | Haus | Planung, Ausführung, Abnahme | |
| Gemischtorientiert | Haus | Planung, Ausführung | Entwurf, Statik, Keller, Dach |

---

## Slide 9: Der Projektstrukturplan (7/12) – Anmerkungen

Der Projektstrukturplan

- muss nicht grafisch dargestellt werden; tabellarische Darstellung ist auch möglich
- hat bereits eindeutige Nummern für die Teilprojekte und Arbeitspakete (PSP-Code)
- könnte auch als Mindmap dargestellt werden
- verzeichnet nicht die notwendigen Ressourcen (Kosten, Mitarbeiter, Material)
- enthält keine zeitlichen Abhängigkeiten und Termine, ist also eine statische Betrachtung
- muss keine logischen Abhängigkeiten zwischen den Arbeitspaketen enthalten
- ist im Wasserfall-PM Basis für viele weitere Pläne, z. B. den Terminplan oder Kostenplan
- wird im Wasserfall-PM bei Bedarf im Projektverlauf angepasst; dies bedarf aber der Genehmigung durch den Lenkungsausschuss.

---

## Slide 10: Der Projektstrukturplan (8/12) – Vorgehen bei der Erstellung

- Der Projektstrukturplan sollte möglichst frühzeitig („zu Beginn des Projekts“) vorliegen.

- Grundsätzlich kann nach einem Top-Down- oder einem Bottom-Up-Ansatz vorgegangen werden. Beim Top-Down-Ansatz wird das zu erstellende Produkt als Ganzes betrachtet und dann zergliedert (vorteilhaft bei neuen Produkten), beim Bottom-Up-Ansatz werden bereits bekannte Arbeitspakete (als Gerüst) aus Standardprojektstrukturplänen verwendet und dann ausgebaut.

- Das „passende Schneiden“ von Arbeitspaketen ist nicht einfach. Achten Sie darauf, dass

  a) die AP nicht zu groß werden und

  b) bei phasenorientierten PSP die AP auch in die einzelnen Phasen passen (bis auf übergreifende Themen).

- Extern zu vergebende Aufgaben müssen immer in eigenen AP untergebracht sein.

- Wenn die AP benannt sind, werden diese durchnummeriert (nach dem bereits dargestellten Schema) und die Erstellung des PSP ist damit (zunächst) beendet.

- Nach der Erstellung des PSPs erfolgt die Zuordnung der AP zu den Verantwortlichen, um dann dort weiter „runtergebrochen“ und spezifiziert zu werden.

- Es gilt die **100%-Regel:** Alles, was im Projekt gemacht wird, steht im PSP. Nur das, was im PSP steht, wird im Projekt auch gemacht. Alle AP zusammen ergeben 100 % des (Teil-)Projekts.

---

## Slide 11: Der Projektstrukturplan (9/12) – Tipps

1. Erstellen Sie unbedingt einen Projektstrukturplan, am besten in Zusammenarbeit mit einigen (späteren) Teammitgliedern!

2. Klären Sie vorab genau die (zeitlichen wie inhaltlichen) Grenzen des Projekts.

3. Planen Sie Zeit für die Erstellung des PSPs ein; für große Projekte kommen schnell mehrere Stunden zusammen!

4. Wenn möglich erstellen Sie den PSP an einer Metaplanwand, um so einen schnellen Gesamtüberblick zu erhalten.

5. Vergeben Sie die Verantwortung für die Arbeitspakete (unabhängig von der Größe) an Einzelpersonen, nicht an Gruppen!

6. Bei der Zuordnung der Zuständigkeiten für die Bearbeitung der Arbeitspakete ist es sinnvoll, die potenziellen Verantwortlichen direkt zu befragen und nicht zu diktieren!

7. Verwenden Sie auf Arbeitspaket-Ebene aktive Formulierungen, so z. B. „Heizung einbauen“, „Heizung planen“ anstatt „Heizung“, um so Mehrdeutigkeiten zu vermeiden.

---

## Slide 12: Der Projektstrukturplan (11/12) – Checkliste

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt eine Checkliste zur Überprüfung der Erstellung und Qualität des Projektstrukturplans.
>
> Die Tabelle enthält sieben Fragen. Für jede Frage kann der Status „Ja“, „Nein“ oder „Offen“ ausgewählt werden.
>
> Eine zusätzliche Spalte dient der Dokumentation erforderlicher Maßnahmen.

| Frage | Ja | Nein | Offen | Maßnahmen |
|---|:---:|:---:|:---:|---|
| Kennt jeder im Team die Bedeutung des Projektstrukturplans? | ☐ | ☐ | ☐ | |
| Wurde auf Standardstrukturpläne zurückgegriffen? | ☐ | ☐ | ☐ | |
| Waren alle (erforderlichen) Experten an der Erstellung beteiligt? | ☐ | ☐ | ☐ | |
| Wurde der Strukturplan auf Vollständigkeit überprüft? (100%-Regel) | ☐ | ☐ | ☐ | |
| Wurden auch allgemeine Tätigkeiten (z. B. Meetings oder Koordinationsaufgaben) eingeplant? | ☐ | ☐ | ☐ | |
| Wird das Projektziel mit den aufgeführten Arbeitspaketen tatsächlich erreicht? | ☐ | ☐ | ☐ | |
| Sind die Bezeichnungen der Arbeitspakete allgemein verständlich und eindeutig gewählt? (Aktive Formulierung?) | ☐ | ☐ | ☐ | |

---

## Slide 13: Die Arbeitspakete (1/5) – Grundsätzliches

Die Arbeitspakete (engl. Work Packages, WP) bilden die kleinsten, nicht mehr zu unterteilenden Teilaufgaben im Projekt.

Sie kommen aus dem Projektstrukturplan und werden i. A. über Arbeitspaketformulare oder direkt über PM-Systeme beschrieben und erfasst.

Die einzelnen Arbeitspakete werden AP-Verantwortlichen zugeordnet und durch diese weiterentwickelt, indem weitere Aktivitäten, benötigte Ressourcen und auch die Kosten ermittelt werden.

Die Arbeitspakete bilden die Basis für alle weiteren Tätigkeiten im Projekt (Planungen, Schätzungen, Fortschrittskontrolle, Vorgangslistendarstellung).

Arbeitspakete sind an Liefergegenständen ausgerichtet.

### Definition nach DIN 69901

Nach /DIN69901/ ist ein Arbeitspaket eine

> „in sich geschlossene Aufgabenstellung innerhalb eines Projekts, die bis zu einem festgelegten Zeitpunkt mit definiertem Ergebnis und Aufwand vollbracht werden kann.“

---

## Slide 14: Die Arbeitspakete (2/5) – Beschreibung

### Arbeitspakete enthalten

- Eine eindeutige ID innerhalb des PSPs (PSP-Code)
- Eine eindeutige Bezeichnung (AP-Bezeichnung)
- Einen Verantwortlichen (AP-Verantwortlicher)
- Eine Dauer
- Einen Aufwand
- (Zeitliche Abhängigkeiten)
- (Logische Abhängigkeiten)

### Merkmale von AP

- Sie werden ggf. noch auf Aktivitätenebene unterteilt.
- Sie bilden die Basis aller weiteren Planungen und Schätzungen sowie des Controllings.

### Größe

„So, dass einfach verfolgt werden kann“:

Maximal 10 % des Gesamtprojekts oder maximal 20 Arbeitstage o. ä.

Auch: **8-80-Stunden-Regel**

> „Nicht weniger als 8, nicht mehr als 80 Stunden“

---

## Slide 15: Die Arbeitspakete (3/5) – Arbeitspaketformular

Das hier dargestellte Formular dient zur Arbeitspaket-Feinplanung; zur Nachverfolgung sollte das Formular erweitert werden.

### Arbeitspaket-Spezifikationen

In Arbeitspaket-Spezifikationen werden nicht alle Arbeitspakete spezifiziert, sondern nur die wichtigen (z. B. neuartige, kritische, komplexe, kostenintensive).

**Quelle:** /PMA31/

> **[Visual / Diagram Content]:**
>
> Die Abbildung zeigt ein leeres Arbeitspaketformular zur detaillierten Planung eines Arbeitspakets.
>
> Das Formular enthält allgemeine Projektinformationen, die eindeutige Identifikation des Arbeitspakets, dessen Verantwortlichen, Voraussetzungen, Ergebnisse, Abhängigkeiten, geschätzte Dauer, Aufwand und Kosten sowie die zugehörigen Aktivitäten.
>
> Am unteren Rand befinden sich Felder zur Dokumentenverwaltung.
>
> Sämtliche Eingabefelder sind in der Originalvorlage leer.

### Arbeitspaketformular

#### Allgemeine Angaben

| Feld | Inhalt |
|---|---|
| Projekt | |
| Projekt-Id | |
| PSP-Code | |
| AP-Bezeichnung | |
| AP-Verantwortlicher | |

#### Inhaltliche Spezifikation

| Feld | Inhalt |
|---|---|
| Voraussetzungen für das Arbeitspaket | |
| Zu erbringende Ergebnisse | |
| Abhängige Arbeitspakete | |
| Benötigte Ergebnisse anderer Arbeitspakete | |

#### Dauer, Aufwand und Kosten

| Gesamtdauer AP | Gesamtaufwand AP | Gesamtkosten AP |
|---|---|---|
| | | |

#### Aktivitäten

| Nr. | Aktivitäten |
|---:|---|
| 1. | |
| 2. | |
| 3. | |
| 4. | |

#### Dokumenteninformationen

| Datum | Version | Status | Erstellt durch |
|---|---|---|---|
| | | | |

---

## Slide 16: Die Arbeitspakete (4/5) – Schätzungen

Bei den Arbeitspaketen müssen (zumindest) Dauer, Aufwand und Kosten geschätzt werden.

Die Schätzung sollte möglichst genau sein, da sie den kompletten Projektverlauf definiert.

Typischerweise wird die Schätzung in einer Schätzklausur (siehe nächste Folie) durch einige oder alle Mitglieder des Projektteams durchgeführt.

Typische Schätzverfahren sind:

### Expertenschätzung

Die Schätzgrößen werden durch einen oder mehrere Experten geschätzt.

### Analogiemethode

Aus bereits beendeten Projekten (mit entsprechender Ähnlichkeit) werden die Größen übernommen.

### Kennzahlenmethode

Aus bereits beendeten Projekten werden Kennzahlen ermittelt und den Kennzahlen des eigenen Projekts gegenübergestellt.

### Brainstorming

Alle Schätzer setzen sich zusammen und tauschen sich über die Größen aus; wird oftmals zur Detailschätzung benutzt.

### Drei-Punkt-Schätzung oder PERT-Schätzung

Drei-Punkt-Schätzung oder PERT-Schätzung (aus der Program Evaluation & Review Technique stammend):

Schätzungen werden mit Wahrscheinlichkeiten belegt und die Größen nach folgender Gleichung geschätzt.

> **[Visual / Diagram Content]:**
>
> Im unteren Bereich der Folie befinden sich zwei Diagramme zur Darstellung von Wahrscheinlichkeitsverteilungen sowie die Formel zur Berechnung der Drei-Punkt-Schätzung.
>
> Das erste Diagramm vergleicht eine gleichmäßige Glockenkurve mit einer typischen Wahrscheinlichkeitsverteilung für Aufwand oder Dauer.
>
> Das zweite Diagramm zeigt eine Häufigkeitsverteilung geschätzter beziehungsweise beobachteter Dauern mit einer beispielhaften Berechnung des Erwartungswertes.

#### Diagramm 1: Wahrscheinlichkeitsverteilung

Sichtbare Achsenbeschriftungen:

- Vertikale Achse: Wahrscheinlichkeit
- Horizontale Achse: Aufwand oder Dauer

Weitere Beschriftungen:

- gleichmäßige Glockenkurve
- 50:50-Wert
- typische Wahrscheinlichkeitsverteilung

Die Grafik enthält zwei überlagerte Kurven:

- Eine annähernd symmetrische Glockenkurve
- Eine asymmetrische, rechtsschiefe Wahrscheinlichkeitsverteilung

Eine vertikale gestrichelte Linie kennzeichnet den Bereich des 50:50-Wertes.

Es ist keine numerische Achsenskalierung angegeben.

#### Diagramm 2: Häufigkeitsverteilung

Sichtbare Achsenbeschriftungen:

- Vertikale Achse: Häufigkeit h
- Horizontale Achse: Dauer [Tage]

Erkennbare Werte auf der horizontalen Achse:

- 1
- 5
- 10

Die Grafik enthält ein Histogramm mit einer darübergelegten gestrichelten Verteilungskurve.

Die Häufigkeit steigt zunächst an, erreicht im mittleren Bereich ihr Maximum und fällt anschließend über einen längeren Bereich ab.

Die dargestellte Beispielrechnung lautet:

$$
\frac{4 + 4 \cdot 7 + 13}{6} = 7{,}5
$$

Die genaue Beschriftung der einzelnen Schätzpunkte sowie sämtliche Balkenhöhen sind in der verfügbaren Bildauflösung nicht zuverlässig lesbar.

[TRANSCRIPTION PENDING: HIGH-RESOLUTION VISUAL REQUIRED FOR EXACT HISTOGRAM DATA AND SMALL ANNOTATIONS]

### Formel der Drei-Punkt-Schätzung

Die Originalgrafik enthält folgende Formel:

$$
Wert = \frac{oW + 4 \cdot mW + pW}{6}
$$

Bezeichnungen entsprechend der Originalfolie:

- pW = pessimistischer Wert
- mW = mittlere Wahrscheinlichkeit
- oW = optimistischster Wert

### Beispielrechnung aus der Grafik

| Schätzgröße | Wert |
|---|---:|
| Optimistischster Wert (oW) | 4 |
| Mittlerer Wert (mW) | 7 |
| Pessimistischer Wert (pW) | 13 |
| Berechneter Wert | 7,5 |

$$
Wert = \frac{4 + 4 \cdot 7 + 13}{6}
$$

$$
Wert = \frac{4 + 28 + 13}{6}
$$

$$
Wert = \frac{45}{6} = 7{,}5
$$

### Visualisierung der Berechnungslogik

Die folgende Mermaid-Grafik visualisiert die in der Originalfolie dargestellte Berechnungsformel. Sie ersetzt nicht die ursprünglichen Wahrscheinlichkeitsdiagramme.

```mermaid
flowchart TD
    O["Optimistischster Wert<br/>oW = 4"]
    M["Mittlerer Wert<br/>mW = 7"]
    P["Pessimistischer Wert<br/>pW = 13"]

    WO["4 × 1 = 4"]
    WM["7 × 4 = 28"]
    WP["13 × 1 = 13"]

    S["Gewichtete Summe<br/>4 + 28 + 13 = 45"]
    D["Division durch 6"]
    E["Berechneter Wert<br/>7,5 Tage"]

    O --> WO
    M --> WM
    P --> WP

    WO --> S
    WM --> S
    WP --> S

    S --> D --> E

    classDef input fill:#e5edf5,stroke:#42668c,color:#222
    classDef calculation fill:#ffffff,stroke:#777777,color:#222
    classDef result fill:#dce7c8,stroke:#82945c,color:#222

    class O,M,P input
    class WO,WM,WP,S,D calculation
    class E result
```

---

## Slide 17: Die Arbeitspakete (5/5) – Schätzklausur

/DIN69901/ definiert die Ablaufschritte einer Schätzklausur wie folgt:

- Auswahl der Experten, welche die Schätzung durchführen;
- Verteilung der Informationen an die Experten;
- (Vorab-)Schätzung des Aufwands durch die Experten;
- Gemeinsame Durchsprache der Schätzergebnisse, insbesondere von Abweichungen (Achtung, auch bei Prämissen und Annahmen);
- Festlegung des gemeinsam getragenen Schätzergebnisses sowie der gemeinsamen Prämissen.

### Ablauf der Schätzklausur

Die folgende Mermaid-Darstellung visualisiert die im Originaltext beschriebenen Ablaufschritte.

```mermaid
flowchart TD
    A["Auswahl der Experten"]

    B["Verteilung der Informationen<br/>an die Experten"]

    C["Vorab-Schätzung des Aufwands<br/>durch die Experten"]

    D["Gemeinsame Durchsprache<br/>der Schätzergebnisse"]

    E["Betrachtung von Abweichungen,<br/>Prämissen und Annahmen"]

    F["Festlegung des gemeinsam<br/>getragenen Schätzergebnisses"]

    G["Festlegung der<br/>gemeinsamen Prämissen"]

    A --> B --> C --> D --> E --> F --> G

    classDef step fill:#e5edf5,stroke:#42668c,color:#222
    classDef result fill:#dce7c8,stroke:#82945c,color:#222

    class A,B,C,D,E step
    class F,G result
```

---

<!--
End of document: P05-Projektstrukturplan.md

Conversion status:
- Source: P05-Projektstrukturplan.pdf.
- All 17 physical PDF pages are represented in their original order.
- All lecturer names, institutional references, institutional logos and corresponding footers have been omitted.
- The chapter numbering is inconsistent in the original document: the title slide uses "03-Projektstrukturplan", while the overview uses "04. Projektstrukturplan". Both have been retained.
- The internal numbering of the WBS section skips 10/12 and 12/12. No additional slides have been invented to fill these gaps.
- The overview lists sections that are not present as separate slides in the supplied PDF, including "Zentraler Plan", "Übung" and "Fragen".
- Slides 5–8: all visible WBS elements, identifiers and hierarchical relationships have been transcribed and reconstructed using Mermaid.
- Slide 8: the comparison table is a supplementary representation of the four original diagrams.
- Slide 15: the original merged-cell form has been converted into several Markdown tables. All identifiable field labels have been retained.
- Slide 16: the PERT formula and visible example calculation have been preserved. Exact histogram frequencies and some small annotations could not be reliably transcribed at the available image resolution.
- Slide 16: the original terminology "mW = mittlere Wahrscheinlichkeit" has been retained in the transcription, without silently correcting it.
- Slide 17: the Mermaid process diagram is supplementary and is derived from the textual sequence of the source.
- Rendered page images were unavailable for slides 2, 3, 4, 9, 10, 11, 13, 14 and 17. Their accessible PDF text was transcribed.
- Mermaid diagrams reconstruct or supplement the original structures without necessarily reproducing their precise graphical arrangement.
- Original German and English terminology has been preserved.
- Minor punctuation, capitalization, obvious typographical errors and line-break normalization have been applied.
- Original technical and methodological statements have not been independently fact-checked.
-->
