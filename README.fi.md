# Thiosphere - Modulaariset Open Source -suojat

[![CERN Open Hardware License v2](https://img.shields.io/badge/License-CERN%20OHL%20v2%20Strongly%20Reciprocal-blue.svg)](LICENSE.md)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-green.svg)](https://www.oshwa.org/)
[![Documentation](https://img.shields.io/badge/Documentation-Complete-brightgreen.svg)](docs/)

[🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇸🇪 Svenska](README.sv.md) | [🇫🇮 Suomi](README.fi.md)

---

# Modulaariset Open Source -suojat

Olemme muotoilleet maailmamme autoille, mutta meillä on vähän muuta käyttää kaikille niille tiloille, jotka olemme antaneet näille koneille. Thiosphere™ luodaan täyttämään tuo tyhjiö tarkoituksella ja kauneudella, jotka määrittelevät sen rohkean ja tehokkaan suunnittelun. Se on Open Source -laitteisto, jota kuka tahansa voi rakentaa ja muokata omiin tarpeisiinsa.

## Johdanto

Yksi thiosphere on valmistettu mahdollisimman vähästä osista, mutta tuloksena on vahva, kevyt ja tilava modulaarinen suoja, joka vie vain 1/2 pysäköintipaikasta. Se on litteä pakattavissa ja voidaan koota yleisillä työkaluilla. Se on modulaarinen, joten voit luoda loputtoman määrän rakennelmia, yksinkertaisesta suojasta monimutkaiseen toimistoon. Se on sekä toiminnallinen että kaunis, ja suunniteltu olemaan toinen paikka, jossa elämä voi kukoistaa - mitä tahansa ja missä tahansa nuo vaatimukset ovat.

![Thiosphere Perusteet](_media/football.png)
![Thiosphere Perusteet](_media/basics.png)
![Thiosphere Litteä Näkymä](_media/flatten.png)

### Open Source -laitteistolisenssi

Ymmärrämme Open Hardware -lisenssimme
CERN Open Hardware License (Version 2 - Vahvasti Vastavuoroinen) varmistaa, että:

- Kaikki suunnitelmien ja muutosten on jaettava avoimesti
- Kaupallinen käyttö on sallittu asianmukaisella viittauksella
- Muokatut versiot on jaettava samalla lisenssillä
- Alkuperäiset luojat on mainittava
- Dokumentaation on oltava saatavilla kaikille muutoksille

![Thiosphere Mittakaava](_media/module.png)
![Thiosphere Mittakaava](_media/scale.png)

## Edut

- **Rakennettu Vahvaksi**: Pallomainen geometria = maksimaalinen lujuus, minimaalinen materiaali
- **Pysyy Viileänä**: Luonnollinen konvektio pitää ympäristön sisällä vakaina
- **Sopii Täydellisesti**: Suunniteltu olemassa oleville pysäköintipaikoille - ei tarvita muutoksia
- **Helppo Rakentaa**: Yksinkertainen geometria tarkoittaa, että voit tehdä sen paikallisesti perustyökaluilla

## Mikä on Thios?

> Numero kaksi kreikaksi kirjoitetaan "δύο" ja äännetään pehmeällä "th" äänellä (thío), harkin kovaa "d" ääntä, jota voisi odottaa. Tämä "thio" etuliite kuvaa täydellisesti Thiosphere™:n kaksisferisen suunnittelun, toisen paikan elämälle.

## Nopea Aloitus

### 📋 Edellytykset

- Perustason puuntyöstötaidot
- Pääsy standardityökaluihin (katso Rakennusopas)
- CERN Open Hardware -lisenssin ymmärtäminen

### 🛠️ Aloittaminen

1. **Tarkista Dokumentaatio**: Aloita [Suunnitteludokumentista](thiosphere-design-document.md)
2. **Tarkista Materiaalit**: Tarkista [Materiaalilista](src/thiosphere-bom.csv)
3. **Ymmärrä Lisenssi**: Lue [CERN Open Hardware License](LICENSE.md)
4. **Aloita Rakentaminen**: Seuraa Rakennusopasta alla

## Rakennusopas

> **Mistä luvut tulevat.** Kaikki alla olevat arvot ovat peräisin nykyisestä CAD-mallista, joka on tiedostossa
> [`src/thiosphere.step`](src/thiosphere.step) (23. joulukuuta 2026). Täydellinen osaluettelo on
> [katkaisuluettelossa](src/thiosphere-cut-list.md) ja [materiaaliluettelossa](src/thiosphere-bom.csv). Vanhempi
> [suunnitteludokumentti](thiosphere-design-document.md), [materiaaliluettelo v0.1](Bill_of_Materials_v.0.1.csv) ja
> `src/thiosphere_0.01.step` kuvaavat aiempia suunnitelmia.

> **Ennen kuin rakennat.** Sahausten ja liitosten raja-arvot ovat alustavia, kunnes yksi kuusikulmio ja yksi liitos on
> sahattu ja pultattu täydessä koossa. Mallille ei ole tehty tuuli- eikä hinauskuormalaskelmaa: anna insinöörin tarkistaa
> kiinnitykset ennen kuin kupoli jätetään ulos tai sitä kuljetetaan.

### Lyhyesti

| | |
|---|---|
| Pituus, ovipäädystä ovipäätyyn | 94 15/16 in (2410.6 mm) |
| Leveys, sivuseinästä sivuseinään | 92 15/16 in (2361.0 mm) |
| Korkeus, lattiatason yläpinnasta lakeen | 76 3/4 in (1949.3 mm) |
| Lattiataso, pituus x leveys | 91 1/2 x 67 3/8 in (2325 x 1712 mm) |
| Moduulin särmä liitoksessa | 18 7/8 in (480.2 mm) |
| Seinä | 5 in: 1/4 levy, 4 1/2 kehys, 1/4 levy |
| Moduulit | **22**, lisäksi lattiataso |
| Paino, vain puu ja vaneri | 699 lb (317 kg) |
| Painavin moduuli | 39 lb (18 kg) |

### Moduulit

| Moduuli | Määrä |
|---|---:|
| Tavallinen kuusikulmio | 8 |
| Ovi (2 vasenta, 2 oikeaa) | 4 |
| Sivuseinä | 2 |
| Viisikulmio, kiinteä | 2 |
| Viisikulmio, yläsaranoitu ikkuna | 2 |
| Kulma (2 vasenta, 2 oikeaa) | 4 |
| **Yhteensä** | **22** |

16 moduulia pultataan toisiinsa. 4 ovea ja 2 yläsaranoitua ikkunaa riippuvat saranoilla.

### Mitä Tarvitset

**Puutavara**

- **56** 2x4-runkopuuta, 8 ft pitkiä (todellinen koko 1 1/2 x 3 1/2 in). 38 halkaistaan rimoiksi, 18 katkotaan kokonaisina.
- **20** 4x8 ft -levyä 1/4 in vaneria 22 ulko- ja 22 sisäpaneelia varten. Huolellinen käsin sijoittelu voi säästää levyjä (12 on pinta-alan mukainen vähimmäismäärä).
- **2** 4x8 ft -levyä 3/4 in vaneria lattiatasoa varten.

**Ruuvit ja pultit**

| Tarvike | Määrä |
|---|---:|
| M6 x 80 uppokantainen kuusiokoloruuvi ja 3/4 in laipallinen iskumutteri | 222 kumpaakin |
| #8 x 3 in trumpettikantainen puuruuvi | 584 |
| #8 x 3 in pienikantainen puuruuvi (sivut toisiinsa) | 384 |
| #8 x 1-1/4 in kupukantainen puuruuvi ja 9/16 in tiivistealuslevy (paneelit) | 1320 |
| #6 x 3/4 in ruostumaton uppokantainen puuruuvi (saranat) | 120 |
| #8 x 3 in / #8 x 2 in uppokantainen terassiruuvi (lattia) | 80 / 102 |
| 1/4 in uppokantainen rakenneruuvi, pituus 3 / 4 / 5 in | 12 kutakin |
| 1/2 x 6-1/2 in kuusiokantapultti, lukkomutteri ja aluslevyt (peräkärry) | 6 |

**Ovet, yläsaranoidut ikkunat ja vesi**

10 ruostumatonta pianosaranaa (12 in), 4 kaasujousta, 2 ovisalpaa, 2 lattiasalpaa, 6 kääntösalpaa, 2 ikkunoiden vedenheitintä,
10 pätkää 3/4 in alumiinikulmalistaa, 42 ft EPDM-putkitiivistettä ja 8 ft massasaumaa. Koot ovat
[materiaaliluettelossa](src/thiosphere-bom.csv).

**Työkalut**

- Pöytäsirkkeli, jossa kallistettava ohutuurainen terä
- Katkaisu- ja jiirisaha, jossa pituusvaste
- Porakone/ruuvinväännin ja pylväsporakone, jos sinulla on sellainen; 5/16 in terä ja 7/8 in Forstner-terä
- Yläjyrsin tai taltta saranasyvennyksiin
- Puristimet ja räikkäliinat, viistemitta, suorakulma, teräsviivain, vesivaaka
- Suojalasit, kuulosuojaimet, pölynaamari

### Rakentaminen Vaihe Vaiheelta

#### 1. Halkaise rimat

Moduulin sivussa on kolme kerrosta: ulkorima, kaksi päätykappaletta, sisärima. Rimaprofiileja on kolme.
Leveä pinta tulee aina ulkopaneelia vasten.

| Sivu | Terän kallistus | Leveä / kapea pinta | Halkaistavat runkopuut | Tehtävät sivut |
|---|---:|---|---:|---:|
| Hex (kahden kuusikulmion välissä) | 20.9° | 2 in / 1 3/8 in (50.0 / 35.5 mm) | 10 | 42 |
| HexPent (viisikulmioliitoksen kuusikulmion puoli) | 18.7° | 1 7/8 in / 1 3/8 in (48.3 / 35.4 mm) | 18 | 44 |
| Pent (viisikulmiomoduuli) | 18.7° | 1 15/16 in / 1 7/16 in (49.2 / 36.3 mm) | 10 | 40 |

#### 2. Katkaise rimat ja kappaleet

Riman molemmissa päissä on sama yhdistelmäsahaus peilikuvana. Pituudet mitataan viistetyltä reunalta, ulospäin olevalta pinnalta.

| Sivu | Jiiri / terän kallistus | Ulkorima | Sisärima | Kappale |
|---|---|---|---|---|
| Hex | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/8 in (454.3 mm) | 4 1/16 in (103.5 mm) |
| HexPent | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 3 15/16 in (99.7 mm) |
| Pent | 36° / 0° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 4 in (101.6 mm) |

Ovissa, sivuseinissä, kulmissa ja yläsaranoiduissa ikkunoissa on omat lyhyemmät ja pidemmät osansa. Niiden pitkät särmät tehdään
päällekkäin pinotuista ja yhteen liitetyistä paloista, ei yhdestä pitkästä rimasta. Ota jokainen näistä mitoista
[katkaisuluettelosta](src/thiosphere-cut-list.md) ja tarkista niiden päätysahaukset STEP-mallista.

#### 3. Poraa ja kokoa sivut

1. Poraa pultinreiät (5/16 in, kohtisuoraan viistettyyn pintaan) ja niiden 7/8 in upotukset.
2. Poraa esireiät kappaleiden ruuveille ja kulmaruuveille.
3. Pinoa ulkorima, kaksi kappaletta ja sisärima; kiinnitä kumpikin pää #8 x 3 in trumpettikantaisilla ruuveilla. Valmis sivu on 4 1/2 in paksu.

#### 4. Rakenna moduulit

1. Aseta sivut renkaaksi tasaiselle penkille ulkopinnat alaspäin. Kuusikulmiokehyksissä Hex- ja HexPent-sivut vuorottelevat.
2. Purista jokainen kulma kiinni ja ruuvaa #8 x 3 in pienikantaiset ruuvit. Tee tämä ennen kuin yhtään paneelia kiinnitetään.
3. Tarkista: kuusikulmion mitta vastakkaisten sivujen välillä on 32 3/4 in (831.8 mm) kaikkiin kolmeen suuntaan; viisikulmion viisi lävistäjää ovat 30 9/16 in (777.0 mm).
4. Kiinnitä ulkopaneelit penkillä (ei sivuseinien paneeleja). Missä paneeli limittyy alemman päälle, limitys on 1 in. Ruuvaa aluslevyllisillä kupukantaruuveilla enintään 6 9/16 in välein.

#### 5. Rakenna lattiataso

Reunapuut ja vasat ovat syrjällään olevia 2x4-puita; valmis lattiataso on 4 1/4 in paksu. Aseta se peräkärryyn (pultattuna) tai
2x4-jalasten päälle ja asenna sitten kaksi 3/4 in vanerista puolikasta.

#### 6. Pystytä ja pulttaa

1. Kiinnitä sivuseinien alajuoksut lattiatasoon.
2. Pystytä alhaalta ylöspäin: sivuseinät, kulmat ja sitten niiden yläpuoliset kuusikulmiot ja viisikulmiot. Tue jokainen.
3. Pulttaa jokainen liitos ennen kuin seuraava moduuli nostetaan ylös: 6 pulttia liitosta kohti, 37 liitosta. Kahden kuusikulmion välissä pultin kannat tulevat ylempään moduuliin; kuusikulmion ja viisikulmion välissä kuusikulmioon.
4. Ruuvaa sivuseinät ja kulmat lattiatasoon.

#### 7. Ovet, yläsaranoidut ikkunat, sisäpaneelit

1. Upota pianosaranat puuhun: 2 ovea kohti ulkoreunaan, 1 yläsaranoitua ikkunaa kohti yläreunaan.
2. Asenna salvat, lattiasalvat ja kaasujouset. Ovet aukeavat 120°, yläsaranoidut ikkunat 90°.
3. Asenna sisäpaneelit sisäpuolelta. Ne peittävät pultin kannat, joten ne tulevat viimeiseksi.

#### 8. Pidä vesi ulkona

Asenna putkitiiviste ovien ja yläsaranoitujen ikkunoiden ympärille sekä ylöspäin käännetyt alumiinireunat ja vedenheittimet niiden yläpuolelle, ja tiivistä
materiaaliluettelossa mainitut saumat. Maalaa tai käsittele kaikki näkyvillä oleva puu.

### Ammattilaisvinkit

- Halkaise saman profiilin kaikki runkopuut kerralla, niin saha säädetään vain kerran
- Sahaa jokaisesta osatyypistä yksi koekappale ja tarkista se viereistä osaa vasten ennen kuin sahaat koko erän
- Merkitse jokainen osa ja moduuli sitä mukaa kuin teet sen: vasemmat ja oikeat osat eivät ole keskenään vaihdettavia

### Resurssit

- [Compound Miter Saw Calculator](https://jansson.us/jcompound.html)

## 📁 Projektirakenne

```
Thiosphere-Open-Source-Repo/
├── README.md                    # Tämä tiedosto (Englanti)
├── README.de.md                 # Saksalainen dokumentaatio
├── README.es.md                 # Espanjalainen dokumentaatio
├── README.fr.md                 # Ranskalainen dokumentaatio
├── README.sv.md                 # Ruotsalainen dokumentaatio
├── README.fi.md                 # Suomalainen dokumentaatio
├── LICENSE.md                   # CERN Open Hardware License v2
├── thiosphere-design-document.md # Täydellinen suunnitteludokumentaatio
├── Bill_of_Materials_v.0.1.csv  # Materiaalilista
├── src/                         # Lähdetiedostot
│   ├── thiosphere.step          # STEP
│   ├── thiosphere-cut-list.md
│   ├── thiosphere-bom.csv
│   ├── thiosphere_0.01.step     # CAD-malli (STEP-muoto)
│   └── thiosphere-fine.stl      # 3D-malli (STL-muoto)
├── _media/                      # Kuvat ja media
└── docs/                        # Lisädokumentaatio
```

## 🤝 Osallistuminen

Tervetuloa osallistumaan Thiosphere-projektiin! Lue osallistumisohjeemme:

1. **Forkkaa repository**
2. **Luo ominaisuus-haara** (`git checkout -b feature/amazing-feature`)
3. **Commitoi muutoksesi** (`git commit -m 'Add some amazing feature'`)
4. **Pushaa haaraan** (`git push origin feature/amazing-feature`)
5. **Avaa Pull Request**

### Osallistumisohjeet

- Noudata CERN Open Hardware License v2 -vaatimuksia
- Dokumentoi kaikki muutokset perusteellisesti
- Sisällytä päivitetty materiaalilista, jos muutokset vaikuttavat materiaaleihin
- Testaa muutoksesi ennen lähettämistä
- Anna selkeä dokumentaatio kaikille uusille ominaisuuksille

## 📄 Lisenssi

Tämä projekti on lisensoitu **CERN Open Hardware License Version 2 - Vahvasti Vastavuoroinen** -lisenssillä. Katso tiedosto [LICENSE.md](LICENSE.md) yksityiskohdista.

## 🔗 Linkit

- **Verkkosivusto**: [https://thiosphere.org](https://thiosphere.org)
- **Suunnitteludokumentti**: [thiosphere-design-document.md](thiosphere-design-document.md)
- **Materiaalilista**: [thiosphere-bom.csv](src/thiosphere-bom.csv)
- **CAD-mallit**: [src/](src/)

## 🙏 Kiitokset

- CERN Open Hardware -lisenssistä
- Open Source -laitteistoyhteisölle
- Kaikille osallistujille ja rakentajille, jotka ovat auttaneet kehittämään Thiospherea

---

**Thiospheres - Domus Opus Est** (suojan työ ei koskaan lopu).

*"Olemme muotoilleet maailmamme autoille, mutta meillä on vähän muuta käyttää kaikille niille tiloille, jotka olemme antaneet näille koneille."*

---

*Tämän projektin on luonut ja sponssaa [thios.co](https://thios.co)*
