# Thiosphere - Modulära Open Source-skydd

[![CERN Open Hardware License v2](https://img.shields.io/badge/License-CERN%20OHL%20v2%20Strongly%20Reciprocal-blue.svg)](LICENSE.md)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-green.svg)](https://www.oshwa.org/)
[![Documentation](https://img.shields.io/badge/Documentation-Complete-brightgreen.svg)](docs/)

[🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇸🇪 Svenska](README.sv.md) | [🇫🇮 Suomi](README.fi.md)

---

# Modulära Open Source-skydd

Vi har formaterat vår värld för bilar, men har lite annat för att använda allt det utrymme vi har gett över till dessa maskiner. En Thiosphere™ skapas för att fylla det tomrummet med ett syfte och skönhet som definierar dess djärva och effektiva design. Det är Open Source-hårdvara som vem som helst kan bygga och modifiera efter sina egna behov.

## Introduktion

En thiosphere är tillverkad av det minsta möjliga antalet delar, men resulterar i ett starkt, lätt och rymligt modulärt skydd som bara tar upp 1/2 av en parkeringsplats. Den är platt packbar och kan monteras med vanliga verktyg. Den är modulär så du kan skapa ett oändligt antal konstruktioner, från ett enkelt skydd till ett komplext kontor. Den är både funktionell och vacker, och designad för att vara en andra plats där livet kan blomstra - vad det än är och var dessa krav finns.

![Thiosphere Grunderna](_media/football.png)
![Thiosphere Grunderna](_media/basics.png)
![Thiosphere Plattvy](_media/flatten.png)

### Open Source-hårdvarulicens

Förstå vår Open Hardware-licens
CERN Open Hardware License (Version 2 - Starkt Reciprok) säkerställer att:

- Alla design och modifieringar måste delas öppet
- Kommersiell användning tillåts med korrekt attribuering
- Modifierade versioner måste delas under samma licens
- Ursprungliga skapare måste erkännas
- Dokumentation måste tillhandahållas för alla ändringar

![Thiosphere Skala](_media/module.png)
![Thiosphere Skala](_media/scale.png)

## Fördelarna

- **Byggt Starkt**: Sfärisk geometri = maximal styrka, minimalt material
- **Håller sig Svalt**: Naturlig konvektion håller miljön stabil inuti
- **Passar Perfekt**: Designad för befintliga parkeringsplatser - inga modifieringar behövs
- **Enkelt att Bygga**: Enkel geometri betyder att du kan göra det lokalt med grundläggande verktyg

## Vad är en Thios?

> Siffran två på grekiska skrivs som "δύο" och uttalas med ett mjukt "th" ljud (thío), snarare än det hårda "d" man skulle förvänta sig. Detta "thio" prefix beskriver perfekt den dubbla sfärens design av Thiosphere™, en andra plats för livet.

## Snabbstart

### 📋 Förutsättningar

- Grundläggande träbearbetningsfärdigheter
- Tillgång till standardverktyg (se Byggguide)
- Förståelse för CERN Open Hardware License

### 🛠️ Komma Igång

1. **Granska Dokumentation**: Börja med [Design-dokumentet](thiosphere-design-document.md)
2. **Kontrollera Material**: Granska [Materiallistan](src/thiosphere-bom.csv)
3. **Förstå Licensen**: Läs [CERN Open Hardware License](LICENSE.md)
4. **Börja Bygga**: Följ Byggguiden nedan

## Byggguide

> **Var siffrorna kommer ifrån.** Alla värden nedan kommer från den aktuella CAD-modellen, den i
> [`src/thiosphere.step`](src/thiosphere.step) (23 december 2026). Den fullständiga dellistan finns i
> [kaplistan](src/thiosphere-cut-list.md) och [materiallistan](src/thiosphere-bom.csv). Det äldre
> [Designdokumentet](thiosphere-design-document.md), [Materiallistan v0.1](Bill_of_Materials_v.0.1.csv) och
> `src/thiosphere_0.01.step` beskriver tidigare konstruktioner.

> **Innan du bygger.** Gränsvärdena för snitt och fogar är preliminära tills en hexagon och en fog har
> kapats och bultats ihop i full skala. Modellen har ingen beräkning av vind- eller bogseringslast: låt en ingenjör kontrollera
> infästningarna innan kupolen får stå utomhus eller transporteras.

### I Korthet

| | |
|---|---|
| Längd, från dörrgavel till dörrgavel | 94 15/16 in (2410.6 mm) |
| Bredd, från sidovägg till sidovägg | 92 15/16 in (2361.0 mm) |
| Höjd, från golvbjälklagets ovansida till hjässan | 76 3/4 in (1949.3 mm) |
| Golvbjälklag, längd x bredd | 91 1/2 x 67 3/8 in (2325 x 1712 mm) |
| Modulkant vid fogen | 18 7/8 in (480.2 mm) |
| Vägg | 5 in: 1/4 skiva, 4 1/2 ram, 1/4 skiva |
| Moduler | **22**, plus golvbjälklaget |
| Vikt, endast trä och plywood | 699 lb (317 kg) |
| Tyngsta modulen | 39 lb (18 kg) |

### Modulerna

| Modul | Antal |
|---|---:|
| Enkel hexagon | 8 |
| Dörr (2 vänster, 2 höger) | 4 |
| Sidovägg | 2 |
| Pentagon, fast | 2 |
| Pentagon, överkantshängt fönster | 2 |
| Hörn (2 vänster, 2 höger) | 4 |
| **Totalt** | **22** |

16 moduler bultas ihop med varandra. De 4 dörrarna och 2 överkantshängda fönstren sitter på gångjärn.

### Det Här Behöver Du

**Virke**

- **56** 2x4-reglar, 8 ft långa (verkligt mått 1 1/2 x 3 1/2 in). 38 klyvs till lister, 18 kapas hela.
- **20** 4x8 ft-skivor 1/4 in plywood för de 22 yttre och 22 inre panelerna. Noggrann utläggning för hand kan spara skivor (12 är minimum räknat på ytan).
- **2** 4x8 ft-skivor 3/4 in plywood för golvbjälklaget.

**Skruvar och bultar**

| Artikel | Antal |
|---|---:|
| M6 x 80 försänkt insexskruv, med 3/4 in islagsmutter med fläns | 222 av varje |
| #8 x 3 in träskruv med trumpetskalle | 584 |
| #8 x 3 in träskruv med liten skalle (sidorna mot varandra) | 384 |
| #8 x 1-1/4 in träskruv med kullrig skalle och 9/16 in tätningsbricka (paneler) | 1320 |
| #6 x 3/4 in rostfri träskruv med försänkt skalle (gångjärn) | 120 |
| #8 x 3 in / #8 x 2 in trallskruv med försänkt skalle (golv) | 80 / 102 |
| 1/4 in konstruktionsskruv med försänkt skalle, 3 / 4 / 5 in lång | 12 av varje |
| 1/2 x 6-1/2 in sexkantsbult, låsmutter och brickor (släpvagn) | 6 |

**Dörrar, överkantshängda fönster och vatten**

10 rostfria pianogångjärn (12 in), 4 gasfjädrar, 2 dörrlås, 2 golvreglar, 6 vridreglar, 2 vattenutkastare till fönstren,
10 längder 3/4 in aluminiumvinkel, 42 ft EPDM-tätningslist med bulb och 8 ft fog med fogmassa. Måtten finns i
[materiallistan](src/thiosphere-bom.csv).

**Verktyg**

- Bordssåg med lutbart tunnsnittsblad
- Kap- och gersåg med stoppkloss
- Borrskruvdragare, och en pelarborrmaskin om du har en; 5/16 in borr och 7/8 in forstnerborr
- Handöverfräs eller stämjärn för gångjärnsurtagen
- Skruvtvingar och spännband, smygvinkel, vinkelhake, stållinjal, vattenpass
- Skyddsglasögon, hörselskydd, dammskydd

### Steg-för-Steg-Bygge

#### 1. Klyv listerna

En modulsida består av tre lager: yttre list, två ändklossar, inre list. Det finns tre listprofiler.
Den breda ytan vänds alltid mot den yttre panelen.

| Sida | Bladlutning | Bred / smal yta | Reglar att klyva | Sidor att tillverka |
|---|---:|---|---:|---:|
| Hex (mellan två hexagoner) | 20.9° | 2 in / 1 3/8 in (50.0 / 35.5 mm) | 10 | 42 |
| HexPent (hexagonsidan av en pentagonfog) | 18.7° | 1 7/8 in / 1 3/8 in (48.3 / 35.4 mm) | 18 | 44 |
| Pent (pentagonmodul) | 18.7° | 1 15/16 in / 1 7/16 in (49.2 / 36.3 mm) | 10 | 40 |

#### 2. Kapa lister och klossar

Listens båda ändar har samma sammansatta snitt, spegelvänt. Längderna mäts på den sneda kanten, utåtvänd yta.

| Sida | Gering / bladlutning | Yttre list | Inre list | Kloss |
|---|---|---|---|---|
| Hex | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/8 in (454.3 mm) | 4 1/16 in (103.5 mm) |
| HexPent | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 3 15/16 in (99.7 mm) |
| Pent | 36° / 0° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 4 in (101.6 mm) |

Dörrar, sidoväggar, hörn och överkantshängda fönster har egna kortare och längre delar. Deras långa kanter byggs
av delar som staplas och fogas ihop, inte av en enda lång list. Hämta vart och ett av dessa mått ur
[kaplistan](src/thiosphere-cut-list.md) och kontrollera deras ändsnitt mot STEP-modellen.

#### 3. Borra och tillverka sidorna

1. Borra bulthålen (5/16 in, vinkelrätt mot den sneda ytan) och deras 7/8 in försänkningar.
2. Förborra för klosskruvarna och hörnskruvarna.
3. Lägg yttre list, två klossar och inre list på varandra; fäst varje ände med #8 x 3 in skruv med trumpetskalle. En färdig sida är 4 1/2 in tjock.

#### 4. Bygg modulerna

1. Lägg sidorna i en ring på en plan bänk, utsidorna nedåt. Hexagonramar har växelvis Hex- och HexPent-sidor.
2. Spänn ihop varje hörn och dra i #8 x 3 in skruvarna med liten skalle. Gör detta innan någon panel sätts på.
3. Kontrollera: en hexagon mäter 32 3/4 in (831.8 mm) mellan motstående sidor, åt alla tre håll; en pentagons fem diagonaler är 30 9/16 in (777.0 mm).
4. Sätt på de yttre panelerna på bänken (inte sidoväggarnas). Där en panel överlappar den under är överlappet 1 in. Skruva med de kullriga skruvarna med bricka, med högst 6 9/16 in mellanrum.

#### 5. Bygg golvbjälklaget

Kantreglar och golvbjälkar är 2x4 på högkant; det färdiga bjälklaget är 4 1/4 in tjockt. Ställ det på släpvagnen (bultat) eller på
medar av 2x4 och lägg sedan på de två halvorna av 3/4 in plywood.

#### 6. Res och bulta

1. Fäst sidoväggarnas syllar i bjälklaget.
2. Res nerifrån och upp: sidoväggar, hörn, sedan hexagonerna och pentagonerna ovanför. Stötta var och en.
3. Bulta varje fog innan nästa modul lyfts upp: 6 bultar per fog, 37 fogar. Mellan två hexagoner sitter bultskallarna i den övre modulen; mellan en hexagon och en pentagon, i hexagonen.
4. Skruva fast sidoväggarna och hörnen i bjälklaget.

#### 7. Dörrar, överkantshängda fönster, inre paneler

1. Fäll in pianogångjärnen i träet: 2 per dörr i ytterkanten, 1 per överkantshängt fönster i överkanten.
2. Montera låsen, golvreglarna och gasfjädrarna. Dörrarna öppnas till 120°, de överkantshängda fönstren till 90°.
3. Sätt de inre panelerna inifrån. De täcker bultskallarna och sätts därför sist.

#### 8. Håll vattnet ute

Montera bulblisten runt dörrarna och de överkantshängda fönstren, de uppvikta aluminiumkanterna och vattenutkastarna ovanför dem, och täta
fogarna som anges i materiallistan. Måla eller försegla allt exponerat trä.

### Proffstips

- Klyv alla reglar för en profil i ett svep, så att sågen bara ställs in en gång
- Kapa en provbit av varje sort och kontrollera den mot grannen innan du kapar hela serien
- Märk varje del och modul när du tillverkar den: vänster- och högerdelar är inte utbytbara

### Resurser

- [Compound Miter Saw Calculator](https://jansson.us/jcompound.html)

## 📁 Projektstruktur

```
Thiosphere-Open-Source-Repo/
├── README.md                    # Denna fil (Engelska)
├── README.de.md                 # Tysk dokumentation
├── README.es.md                 # Spansk dokumentation
├── README.fr.md                 # Fransk dokumentation
├── README.sv.md                 # Svensk dokumentation
├── README.fi.md                 # Finsk dokumentation
├── LICENSE.md                   # CERN Open Hardware License v2
├── thiosphere-design-document.md # Komplett designdokumentation
├── Bill_of_Materials_v.0.1.csv  # Materiallista
├── src/                         # Källfiler
│   ├── thiosphere.step          # STEP
│   ├── thiosphere-cut-list.md
│   ├── thiosphere-bom.csv
│   ├── thiosphere_0.01.step     # CAD-modell (STEP-format)
│   └── thiosphere-fine.stl      # 3D-modell (STL-format)
├── _media/                      # Bilder och media
└── docs/                        # Ytterligare dokumentation
```

## 🤝 Bidra

Vi välkomnar bidrag till Thiosphere-projektet! Läs våra bidragsriktlinjer:

1. **Forka repository**
2. **Skapa en funktionsgren** (`git checkout -b feature/amazing-feature`)
3. **Committa dina ändringar** (`git commit -m 'Add some amazing feature'`)
4. **Pusha till grenen** (`git push origin feature/amazing-feature`)
5. **Öppna en Pull Request**

### Bidragsriktlinjer

- Följ CERN Open Hardware License v2-kraven
- Dokumentera alla modifieringar grundligt
- Inkludera uppdaterad materiallista om ändringar påverkar material
- Testa dina modifieringar före inlämning
- Tillhandahåll tydlig dokumentation för alla nya funktioner

## 📄 Licens

Detta projekt är licensierad under **CERN Open Hardware License Version 2 - Starkt Reciprok**. Se filen [LICENSE.md](LICENSE.md) för detaljer.

## 🔗 Länkar

- **Webbplats**: [https://thiosphere.org](https://thiosphere.org)
- **Design-dokument**: [thiosphere-design-document.md](thiosphere-design-document.md)
- **Materiallista**: [Bill_of_Materials_v.0.0.1.csv](Bill_of_Materials_v.0.1.csv)
- **CAD-modeller**: [src/](src/)

## 🙏 Tacksägelser

- CERN för Open Hardware License
- Open Source-hårdvarusamhället
- Alla bidragsgivare och byggare som har hjälpt till att utveckla Thiosphere

---

**Thiospheres - Domus Opus Est** (arbetet med skydd tar aldrig slut).

*"Vi har formaterat vår värld för bilar, men har lite annat för att använda allt det utrymme vi har gett över till dessa maskiner."*

---

*Detta projekt skapas och sponsras av [thios.co](https://thios.co)*
