# Thiosphere - Modulare Open-Source-Unterkünfte

[![CERN Open Hardware License v2](https://img.shields.io/badge/License-CERN%20OHL%20v2%20Strongly%20Reciprocal-blue.svg)](LICENSE.md)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-green.svg)](https://www.oshwa.org/)
[![Documentation](https://img.shields.io/badge/Documentation-Complete-brightgreen.svg)](docs/)

[🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇸🇪 Svenska](README.sv.md) | [🇫🇮 Suomi](README.fi.md)

---

# Modulare Open-Source-Unterkünfte

Wir haben unsere Welt für Autos formatiert, haben aber wenig anderes, um all den Platz zu nutzen, den wir diesen Maschinen überlassen haben. Ein Thiosphere™ wird geschaffen, um diese Lücke mit einem Zweck und einer Schönheit zu füllen, die sein kühnes und effizientes Design definiert. Es ist Open Source Hardware, die jeder nach seinen eigenen Bedürfnissen bauen und modifizieren kann.

## Einführung

Ein Thiosphere besteht aus der kleinstmöglichen Anzahl von Teilen und ergibt dennoch einen starken, leichten und geräumigen, modulare Unterkunft, die nur 1/2 eines Parkplatzes einnimmt. Er ist flach packbar und kann mit gewöhnlichen Werkzeugen montiert werden. Er ist modular, sodass Sie eine endlose Anzahl von Bauwerken schaffen können, von einem einfachen Unterschlupf bis zu einem komplexen Büro. Er ist sowohl funktional als auch schön und so konzipiert, dass er ein zweiter Ort ist, an dem das Leben gedeihen kann - was auch immer und wo auch immer diese Anforderungen sind.

![Thiosphere Grundlagen](_media/football.png)
![Thiosphere Grundlagen](_media/basics.png)
![Thiosphere Flachansicht](_media/flatten.png)

### Open Source Hardware Lizenz

Verständnis unserer Open Hardware Lizenz
Die CERN Open Hardware License (Version 2 - Strongly Reciprocal) stellt sicher, dass:

- Alle Designs und Modifikationen müssen offen geteilt werden
- Kommerzielle Nutzung ist mit ordnungsgemäßer Namensnennung erlaubt
- Modifizierte Versionen müssen unter derselben Lizenz geteilt werden
- Ursprüngliche Ersteller müssen anerkannt werden
- Dokumentation muss für alle Änderungen bereitgestellt werden

![Thiosphere Maßstab](_media/module.png)
![Thiosphere Maßstab](_media/scale.png)

## Die Vorteile

- **Stark gebaut**: Sphärische Geometrie = maximale Stärke, minimales Material
- **Bleibt kühl**: Natürliche Konvektion hält die Umgebung innen stabil
- **Passt perfekt**: Konzipiert für bestehende Parkplätze - keine Modifikationen erforderlich
- **Einfach zu bauen**: Einfache Geometrie bedeutet, Sie können es lokal mit grundlegenden Werkzeugen herstellen

## Was ist ein Thios?

> Die Zahl zwei wird im Griechischen als "δύο" geschrieben und mit einem weichen "th" Laut (thío) ausgesprochen, anstatt des harten "d", den man erwarten könnte. Dieses "thio" Präfix beschreibt perfekt das Dual-Sphären-Design des Thiosphere™, einen zweiten Ort für das Leben.

## Schnellstart

### 📋 Voraussetzungen

- Grundlegende Holzbearbeitungsfähigkeiten
- Zugang zu Standardwerkzeugen (siehe Bauanleitung)
- Verständnis der CERN Open Hardware License

### 🛠️ Erste Schritte

1. **Dokumentation prüfen**: Beginnen Sie mit dem [Design-Dokument](thiosphere-design-document.md)
2. **Materialien prüfen**: Überprüfen Sie die [Stückliste](src/thiosphere-bom.csv)
3. **Lizenz verstehen**: Lesen Sie die [CERN Open Hardware License](LICENSE.md)
4. **Mit dem Bau beginnen**: Folgen Sie der Bauanleitung unten

## Bauanleitung

> **Woher diese Zahlen stammen.** Alle Werte unten stammen aus dem aktuellen CAD-Modell, dem in
> [`src/thiosphere.step`](src/thiosphere.step) (23. Dezember 2026). Die vollständige Teileliste steht in der
> [Zuschnittliste](src/thiosphere-cut-list.md) und in der [Stückliste](src/thiosphere-bom.csv). Das ältere
> [Designdokument](thiosphere-design-document.md), die [Stückliste v0.1](Bill_of_Materials_v.0.1.csv) und
> `src/thiosphere_0.01.step` beschreiben frühere Entwürfe.

> **Bevor Sie bauen.** Die Grenzwerte für Schnitte und Verbindungen sind vorläufig, bis ein Sechseck und eine Verbindung
> in Originalgröße zugeschnitten und verschraubt worden sind. Für das Modell gibt es keine Berechnung der Wind- oder Schlepplast:
> Lassen Sie die Befestigungen von einem Ingenieur prüfen, bevor die Kuppel im Freien steht oder transportiert wird.

### Auf einen Blick

| | |
|---|---|
| Länge, von Türende zu Türende | 94 15/16 in (2410.6 mm) |
| Breite, von Seitenwand zu Seitenwand | 92 15/16 in (2361.0 mm) |
| Höhe, Oberkante Deck bis Scheitel | 76 3/4 in (1949.3 mm) |
| Bodendeck, Länge x Breite | 91 1/2 x 67 3/8 in (2325 x 1712 mm) |
| Modulkante an der Fuge | 18 7/8 in (480.2 mm) |
| Wand | 5 in: 1/4 Beplankung, 4 1/2 Rahmen, 1/4 Beplankung |
| Module | **22**, plus das Bodendeck |
| Gewicht, nur Holz und Sperrholz | 699 lb (317 kg) |
| Schwerstes Modul | 39 lb (18 kg) |

### Die Module

| Modul | Anzahl |
|---|---:|
| Einfaches Sechseck | 8 |
| Tür (2 links, 2 rechts) | 4 |
| Seitenwand | 2 |
| Fünfeck, fest | 2 |
| Fünfeck, Klappfenster | 2 |
| Ecke (2 links, 2 rechts) | 4 |
| **Summe** | **22** |

16 Module sind miteinander verschraubt. Die 4 Türen und 2 Klappfenster hängen an Scharnieren.

### Was Sie brauchen

**Holz**

- **56** 2x4-Kanthölzer, 8 ft lang (Istmaß 1 1/2 x 3 1/2 in). 38 werden zu Leisten aufgetrennt, 18 werden ganz zugeschnitten.
- **20** 4x8-ft-Platten 1/4 in Sperrholz für die 22 äußeren und 22 inneren Paneele. Sorgfältiges Schachteln von Hand kann Platten sparen (12 ist nach Fläche das Minimum).
- **2** 4x8-ft-Platten 3/4 in Sperrholz für das Bodendeck.

**Schrauben und Bolzen**

| Teil | Menge |
|---|---:|
| M6 x 80 Senkkopfschraube mit Innensechskant, mit 3/4 in Einschlagmutter mit Flansch | je 222 |
| #8 x 3 in Holzschraube mit Trompetenkopf | 584 |
| #8 x 3 in Holzschraube mit kleinem Senkkopf (Seiten miteinander) | 384 |
| #8 x 1-1/4 in Holzschraube mit Flachrundkopf und 9/16 in Dichtscheibe (Paneele) | 1320 |
| #6 x 3/4 in Senkkopf-Holzschraube aus Edelstahl (Scharniere) | 120 |
| #8 x 3 in / #8 x 2 in Senkkopf-Terrassenschraube (Boden) | 80 / 102 |
| 1/4 in Senkkopf-Konstruktionsschraube, 3 / 4 / 5 in lang | je 12 |
| 1/2 x 6-1/2 in Sechskantschraube, Sicherungsmutter und Unterlegscheiben (Anhänger) | 6 |

**Türen, Klappfenster und Wasser**

10 Klavierbänder aus Edelstahl (12 in), 4 Gasdruckfedern, 2 Türverschlüsse, 2 Bodenriegel, 6 Drehriegel, 2 Wasserspeier für die Klappfenster,
10 Stücke 3/4 in Aluminiumwinkel, 42 ft EPDM-Hohlprofildichtung und 8 ft Dichtstofffuge. Die Maße stehen in der
[Stückliste](src/thiosphere-bom.csv).

**Werkzeug**

- Tischkreissäge mit schwenkbarem Sägeblatt mit dünner Schnittfuge
- Kapp- und Gehrungssäge mit Anschlagklotz
- Bohrschrauber, und eine Ständerbohrmaschine, falls vorhanden; 5/16 in Bohrer und 7/8 in Forstnerbohrer
- Oberfräse oder Stemmeisen für die Scharniertaschen
- Schraubzwingen und Spanngurte, Schmiege, Winkel, Stahllineal, Wasserwaage
- Schutzbrille, Gehörschutz, Staubmaske

### Schritt-für-Schritt-Bau

#### 1. Die Leisten auftrennen

Eine Modulseite besteht aus drei Lagen: äußere Leiste, zwei Endklötze, innere Leiste. Es gibt drei Leistenquerschnitte.
Die breite Fläche zeigt immer zum Außenpaneel.

| Seite | Blattneigung | Breite / schmale Fläche | Aufzutrennende Kanthölzer | Herzustellende Seiten |
|---|---:|---|---:|---:|
| Hex (zwischen zwei Sechsecken) | 20.9° | 2 in / 1 3/8 in (50.0 / 35.5 mm) | 10 | 42 |
| HexPent (Sechseckseite einer Fünfeckfuge) | 18.7° | 1 7/8 in / 1 3/8 in (48.3 / 35.4 mm) | 18 | 44 |
| Pent (Fünfeckmodul) | 18.7° | 1 15/16 in / 1 7/16 in (49.2 / 36.3 mm) | 10 | 40 |

#### 2. Leisten und Klötze zuschneiden

Beide Enden einer Leiste haben denselben Schifterschnitt, gespiegelt. Die Längen gelten an der schrägen Kante, außen liegende Fläche.

| Seite | Gehrung / Blattneigung | Äußere Leiste | Innere Leiste | Klotz |
|---|---|---|---|---|
| Hex | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/8 in (454.3 mm) | 4 1/16 in (103.5 mm) |
| HexPent | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 3 15/16 in (99.7 mm) |
| Pent | 36° / 0° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 4 in (101.6 mm) |

Türen, Seitenwände, Ecken und Klappfenster haben eigene kürzere und längere Teile. Ihre langen Kanten werden
aus übereinandergelegten und verbundenen Stücken gebaut, nicht aus einer langen Leiste. Entnehmen Sie jedes dieser Maße der
[Zuschnittliste](src/thiosphere-cut-list.md) und prüfen Sie ihre Endschnitte am STEP-Modell.

#### 3. Die Seiten bohren und herstellen

1. Bohren Sie die Bolzenlöcher (5/16 in, rechtwinklig zur schrägen Fläche) und ihre 7/8 in Senkungen.
2. Bohren Sie die Führungslöcher für die Klotzschrauben und die Eckschrauben vor.
3. Legen Sie äußere Leiste, zwei Klötze und innere Leiste übereinander; befestigen Sie jedes Ende mit #8 x 3 in Schrauben mit Trompetenkopf. Eine fertige Seite ist 4 1/2 in dick.

#### 4. Die Module bauen

1. Legen Sie die Seiten auf einer ebenen Werkbank zum Ring, die Außenflächen nach unten. Sechseckrahmen wechseln zwischen Hex- und HexPent-Seiten ab.
2. Spannen Sie jede Ecke zu und drehen Sie die #8 x 3 in Schrauben mit kleinem Senkkopf ein. Tun Sie dies, bevor ein Paneel aufgebracht wird.
3. Prüfen: Ein Sechseck misst 32 3/4 in (831.8 mm) über die Flächen, in allen drei Richtungen; die fünf Diagonalen eines Fünfecks sind 30 9/16 in (777.0 mm) lang.
4. Montieren Sie die Außenpaneele auf der Werkbank (nicht die der Seitenwände). Wo ein Paneel das darunterliegende überlappt, beträgt die Überlappung 1 in. Verschrauben Sie mit den Flachrundkopfschrauben mit Dichtscheibe im Abstand von höchstens 6 9/16 in.

#### 5. Das Bodendeck bauen

Rahmen und Balken sind hochkant gestellte 2x4; das fertige Deck ist 4 1/4 in dick. Setzen Sie es auf den Anhänger (verschraubt) oder auf
2x4-Kufen und legen Sie dann die beiden Hälften aus 3/4 in Sperrholz auf.

#### 6. Aufrichten und verschrauben

1. Befestigen Sie die Schwellen der Seitenwände am Deck.
2. Bauen Sie von unten nach oben auf: Seitenwände, Ecken, dann darüber die Sechsecke und Fünfecke. Stützen Sie jedes ab.
3. Verschrauben Sie jede Fuge, bevor das nächste Modul hinaufkommt: 6 Bolzen je Fuge, 37 Fugen. Zwischen zwei Sechsecken sitzen die Bolzenköpfe im oberen Modul; zwischen einem Sechseck und einem Fünfeck im Sechseck.
4. Verschrauben Sie die Seitenwände und Ecken mit dem Deck.

#### 7. Türen, Klappfenster, Innenpaneele

1. Lassen Sie die Klavierbänder in das Holz ein: 2 je Tür an der Außenkante, 1 je Klappfenster an der Oberkante.
2. Montieren Sie die Verschlüsse, Bodenriegel und Gasdruckfedern. Die Türen öffnen bis 120°, die Klappfenster bis 90°.
3. Montieren Sie die Innenpaneele von innen. Sie verdecken die Bolzenköpfe und kommen deshalb zuletzt.

#### 8. Wasser draußen halten

Bringen Sie die Hohlprofildichtung rund um die Türen und Klappfenster an, darüber die aufgekanteten Aluminiumkanten und Wasserspeier, und dichten Sie
die in der Stückliste aufgeführten Fugen ab. Streichen oder versiegeln Sie alle freiliegenden Holzflächen.

### Profi-Tipps

- Trennen Sie alle Kanthölzer eines Querschnitts in einem Durchgang auf, damit die Säge nur einmal eingestellt wird
- Schneiden Sie von jeder Art ein Probestück und prüfen Sie es am Nachbarteil, bevor Sie die Serie schneiden
- Kennzeichnen Sie jedes Teil und Modul schon beim Herstellen: Linke und rechte Teile sind nicht austauschbar

### Ressourcen

- [Compound Miter Saw Calculator](https://jansson.us/jcompound.html)

## 📁 Projektstruktur

```
Thiosphere-Open-Source-Repo/
├── README.md                    # Diese Datei (Englisch)
├── README.de.md                 # Deutsche Dokumentation
├── README.es.md                 # Spanische Dokumentation
├── README.fr.md                 # Französische Dokumentation
├── README.sv.md                 # Schwedische Dokumentation
├── README.fi.md                 # Finnische Dokumentation
├── LICENSE.md                   # CERN Open Hardware License v2
├── thiosphere-design-document.md # Vollständige Design-Dokumentation
├── Bill_of_Materials_v.0.1.csv  # Materialliste
├── src/                         # Quelldateien
│   ├── thiosphere.step          # STEP
│   ├── thiosphere-cut-list.md
│   ├── thiosphere-bom.csv
│   ├── thiosphere_0.01.step     # CAD-Modell (STEP-Format)
│   └── thiosphere-fine.stl      # 3D-Modell (STL-Format)
├── _media/                      # Bilder und Medien
└── docs/                        # Zusätzliche Dokumentation
```

## 🤝 Beitragen

Wir begrüßen Beiträge zum Thiosphere-Projekt! Bitte lesen Sie unsere Beitragsrichtlinien:

1. **Repository forken**
2. **Feature-Branch erstellen** (`git checkout -b feature/amazing-feature`)
3. **Änderungen committen** (`git commit -m 'Add some amazing feature'`)
4. **Zum Branch pushen** (`git push origin feature/amazing-feature`)
5. **Pull Request öffnen**

### Beitragsrichtlinien

- Folgen Sie den CERN Open Hardware License v2 Anforderungen
- Dokumentieren Sie alle Modifikationen gründlich
- Fügen Sie aktualisierte Stückliste hinzu, wenn Änderungen Materialien betreffen
- Testen Sie Ihre Modifikationen vor der Einreichung
- Stellen Sie klare Dokumentation für alle neuen Funktionen bereit

## 📄 Lizenz

Dieses Projekt ist unter der **CERN Open Hardware License Version 2 - Strongly Reciprocal** lizenziert. Siehe die [LICENSE.md](LICENSE.md) Datei für Details.

## 🔗 Links

- **Website**: [https://thiosphere.org](https://thiosphere.org)
- **Design-Dokument**: [thiosphere-design-document.md](thiosphere-design-document.md)
- **Stückliste**: [thiosphere-bom.csv](src/thiosphere-bom.csv)
- **CAD-Modelle**: [src/](src/)

## 🙏 Danksagungen

- CERN für die Open Hardware License
- Die Open Source Hardware Community
- Alle Mitwirkenden und Bauherren, die bei der Entwicklung des Thiosphere geholfen haben

---

**Thiospheres - Domus Opus Est** (die Arbeit am Obdach endet nie).

*"Wir haben unsere Welt für Autos formatiert, haben aber wenig anderes, um all den Platz zu nutzen, den wir diesen Maschinen überlassen haben."*

---

*Dieses Projekt wird erstellt und gesponsert von [thios.co](https://thios.co)*
