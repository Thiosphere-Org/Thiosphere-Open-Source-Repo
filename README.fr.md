# Thiosphere - Abris Modulaires Open Source

[![CERN Open Hardware License v2](https://img.shields.io/badge/License-CERN%20OHL%20v2%20Strongly%20Reciprocal-blue.svg)](LICENSE.md)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-green.svg)](https://www.oshwa.org/)
[![Documentation](https://img.shields.io/badge/Documentation-Complete-brightgreen.svg)](docs/)

[🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇸🇪 Svenska](README.sv.md) | [🇫🇮 Suomi](README.fi.md)

---

# Abris Modulaires Open Source

Nous avons formaté notre monde pour les voitures, mais nous avons peu d'autre chose pour utiliser tout cet espace que nous avons cédé à ces machines. Un Thiosphere™ est créé pour combler ce vide avec un but et une beauté qui définissent son design audacieux et efficace. C'est du Hardware Open Source que n'importe qui peut construire et modifier selon ses propres besoins.

## Introduction

Un thiosphere est fabriqué avec le minimum de pièces possible, mais résulte en un abri modulaire fort, léger et spacieux qui n'occupe que 1/2 d'une place de stationnement. Il est emballable à plat et peut être assemblé avec des outils communs. Il est modulaire pour que vous puissiez créer un nombre infini de structures, d'un simple abri à un bureau complexe. Il est à la fois fonctionnel et beau, et conçu pour être un second lieu où la vie peut s'épanouir - quoi que ce soit et où que soient ces exigences.

![Bases du Thiosphere](_media/football.png)
![Bases du Thiosphere](_media/basics.png)
![Vue Aplatrie du Thiosphere](_media/flatten.png)

### Licence Hardware Open Source

Comprendre Notre Licence Hardware Open Source
La Licence Hardware Open Source de CERN (Version 2 - Fortement Réciproque) assure que :

- Tous les designs et modifications doivent être partagés ouvertement
- L'utilisation commerciale est permise avec l'attribution appropriée
- Les versions modifiées doivent être partagées sous la même licence
- Les créateurs originaux doivent être crédités
- La documentation doit être fournie pour tous les changements

![Échelle du Thiosphere](_media/module.png)
![Échelle du Thiosphere](_media/scale.png)

## Les Avantages

- **Construit Fort** : Géométrie sphérique = force maximale, matériau minimal
- **Reste Frais** : La convection naturelle maintient l'environnement stable à l'intérieur
- **S'Intègre Parfaitement** : Conçu pour les places de stationnement existantes - aucune modification nécessaire
- **Facile à Construire** : Géométrie simple signifie que vous pouvez le faire localement avec des outils de base

## Qu'est-ce qu'un Thios ?

> Le nombre deux en grec s'écrit "δύο" et se prononce avec un son "th" doux (thío), plutôt que le "d" dur qu'on pourrait attendre. Ce préfixe "thio" décrit parfaitement le design à double sphère du Thiosphere™, un second lieu pour la vie.

## Démarrage Rapide

### 📋 Prérequis

- Compétences de base en menuiserie
- Accès aux outils standard (voir Guide de Construction)
- Compréhension de la Licence Hardware Open Source de CERN

### 🛠️ Premiers Pas

1. **Examiner la Documentation** : Commencez par le [Document de Design](thiosphere-design-document.md)
2. **Vérifier les Matériaux** : Consultez la [Liste des Matériaux](src/thiosphere-bom.csv)
3. **Comprendre la Licence** : Lisez la [Licence Hardware Open Source de CERN](LICENSE.md)
4. **Commencer la Construction** : Suivez le Guide de Construction ci-dessous

## Guide de Construction

> **D'où viennent ces chiffres.** Toutes les valeurs ci-dessous viennent du modèle CAO actuel, celui qui se trouve dans
> [`src/thiosphere.step`](src/thiosphere.step) (23 décembre 2026). La liste complète des pièces figure dans la
> [liste de débit](src/thiosphere-cut-list.md) et dans la [nomenclature](src/thiosphere-bom.csv). L'ancien
> [Document de Conception](thiosphere-design-document.md), la [Nomenclature v0.1](Bill_of_Materials_v.0.1.csv) et
> `src/thiosphere_0.01.step` décrivent des conceptions antérieures.

> **Avant de construire.** Les limites de coupe et d'assemblage sont provisoires tant qu'un hexagone et un assemblage n'ont pas été
> coupés et boulonnés en vraie grandeur. Le modèle ne comporte aucun calcul de charge de vent ou de remorquage : faites vérifier les
> fixations par un ingénieur avant que le dôme reste dehors ou soit transporté.

### En un Coup d'Œil

| | |
|---|---|
| Longueur, d'une extrémité à porte à l'autre | 94 15/16 in (2410.6 mm) |
| Largeur, d'une paroi latérale à l'autre | 92 15/16 in (2361.0 mm) |
| Hauteur, du dessus du plancher au sommet | 76 3/4 in (1949.3 mm) |
| Plancher, longueur x largeur | 91 1/2 x 67 3/8 in (2325 x 1712 mm) |
| Arête du module au joint | 18 7/8 in (480.2 mm) |
| Paroi | 5 in : 1/4 parement, 4 1/2 cadre, 1/4 parement |
| Modules | **22**, plus le plancher |
| Poids, bois et contreplaqué seuls | 699 lb (317 kg) |
| Module le plus lourd | 39 lb (18 kg) |

### Les Modules

| Module | Nombre |
|---|---:|
| Hexagone simple | 8 |
| Porte (2 gauches, 2 droites) | 4 |
| Paroi latérale | 2 |
| Pentagone, fixe | 2 |
| Pentagone, fenêtre à l'italienne | 2 |
| Angle (2 gauches, 2 droits) | 4 |
| **Total** | **22** |

16 modules sont boulonnés les uns aux autres. Les 4 portes et les 2 fenêtres à l'italienne sont montées sur charnières.

### Ce Dont Vous Aurez Besoin

**Bois**

- **56** montants 2x4 de 8 ft de long (cotes réelles 1 1/2 x 3 1/2 in). 38 sont refendus en tasseaux, 18 sont coupés entiers.
- **20** panneaux 4x8 ft de contreplaqué 1/4 in pour les 22 panneaux extérieurs et les 22 intérieurs. Une imbrication soignée à la main peut économiser des panneaux (12 est le minimum d'après la surface).
- **2** panneaux 4x8 ft de contreplaqué 3/4 in pour le plancher.

**Vis et boulons**

| Article | Qté |
|---|---:|
| Vis M6 x 80 à tête fraisée à six pans creux, avec écrou à griffes à collerette de 3/4 in | 222 de chaque |
| Vis à bois #8 x 3 in à tête trompette | 584 |
| Vis à bois #8 x 3 in à petite tête (côtés entre eux) | 384 |
| Vis à bois #8 x 1-1/4 in à tête cylindrique large avec rondelle d'étanchéité de 9/16 in (panneaux) | 1320 |
| Vis à bois #6 x 3/4 in en inox à tête fraisée (charnières) | 120 |
| Vis de terrasse #8 x 3 in / #8 x 2 in à tête fraisée (plancher) | 80 / 102 |
| Vis de structure à tête fraisée 1/4 in, 3 / 4 / 5 in de long | 12 de chaque |
| Boulon à tête hexagonale 1/2 x 6-1/2 in, écrou frein et rondelles (remorque) | 6 |

**Portes, fenêtres à l'italienne et eau**

10 charnières piano en inox (12 in), 4 vérins à gaz, 2 loquets de porte, 2 verrous de sol, 6 tourniquets, 2 gargouilles de fenêtre,
10 longueurs de cornière aluminium de 3/4 in, 42 ft de joint bulbe en EPDM et 8 ft de joint au mastic. Les dimensions figurent dans la
[nomenclature](src/thiosphere-bom.csv).

**Outils**

- Scie sur table à lame fine inclinable
- Scie à onglet radiale avec butée
- Perceuse-visseuse, et une perceuse à colonne si vous en avez une ; mèche de 5/16 in et mèche Forstner de 7/8 in
- Défonceuse ou ciseau à bois pour les entailles de charnières
- Serre-joints et sangles à cliquet, fausse équerre, équerre, règle en acier, niveau
- Lunettes de sécurité, protection auditive, masque anti-poussière

### Construction Étape par Étape

#### 1. Refendez les tasseaux

Un côté de module comporte trois couches : tasseau extérieur, deux cales d'extrémité, tasseau intérieur. Il y a trois sections de tasseau.
La face large est toujours tournée vers le panneau extérieur.

| Côté | Inclinaison de la lame | Face large / étroite | Montants à refendre | Côtés à fabriquer |
|---|---:|---|---:|---:|
| Hex (entre deux hexagones) | 20.9° | 2 in / 1 3/8 in (50.0 / 35.5 mm) | 10 | 42 |
| HexPent (côté hexagone d'un joint avec un pentagone) | 18.7° | 1 7/8 in / 1 3/8 in (48.3 / 35.4 mm) | 18 | 44 |
| Pent (module pentagonal) | 18.7° | 1 15/16 in / 1 7/16 in (49.2 / 36.3 mm) | 10 | 40 |

#### 2. Coupez les tasseaux et les cales

Les deux extrémités d'un tasseau ont la même coupe composée, en miroir. Les longueurs se mesurent sur l'arête inclinée, face extérieure.

| Côté | Onglet / inclinaison de la lame | Tasseau extérieur | Tasseau intérieur | Cale |
|---|---|---|---|---|
| Hex | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/8 in (454.3 mm) | 4 1/16 in (103.5 mm) |
| HexPent | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 3 15/16 in (99.7 mm) |
| Pent | 36° / 0° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 4 in (101.6 mm) |

Les portes, parois latérales, angles et fenêtres à l'italienne ont leurs propres pièces, plus courtes et plus longues. Leurs grandes arêtes sont faites
de pièces empilées et assemblées, pas d'un seul long tasseau. Prenez chacune de ces dimensions dans la
[liste de débit](src/thiosphere-cut-list.md) et vérifiez leurs coupes d'extrémité sur le modèle STEP.

#### 3. Percez et fabriquez les côtés

1. Percez les trous de boulons (5/16 in, d'équerre à la face inclinée) et leurs lamages de 7/8 in.
2. Percez les avant-trous pour les vis des cales et les vis d'angle.
3. Empilez le tasseau extérieur, deux cales et le tasseau intérieur ; fixez chaque extrémité avec des vis #8 x 3 in à tête trompette. Un côté terminé fait 4 1/2 in d'épaisseur.

#### 4. Construisez les modules

1. Disposez les côtés en anneau sur un établi plat, faces extérieures vers le bas. Les cadres hexagonaux alternent côtés Hex et HexPent.
2. Fermez chaque angle au serre-joint et vissez les vis #8 x 3 in à petite tête. Faites-le avant de poser le moindre panneau.
3. Vérifiez : un hexagone mesure 32 3/4 in (831.8 mm) entre plats, dans les trois directions ; les cinq diagonales d'un pentagone font 30 9/16 in (777.0 mm).
4. Posez les panneaux extérieurs sur l'établi (pas ceux des parois latérales). Là où un panneau recouvre celui du dessous, le recouvrement est de 1 in. Vissez avec les vis à tête cylindrique large à rondelle, espacées d'au plus 6 9/16 in.

#### 5. Construisez le plancher

La ceinture et les solives sont des 2x4 sur chant ; le plancher terminé fait 4 1/4 in d'épaisseur. Posez-le sur la remorque (boulonné) ou sur
des patins en 2x4, puis mettez en place les deux moitiés en contreplaqué de 3/4 in.

#### 6. Levez et boulonnez

1. Fixez au plancher les lisses basses des parois latérales.
2. Montez de bas en haut : parois latérales, angles, puis les hexagones et pentagones au-dessus. Étayez chacun d'eux.
3. Boulonnez chaque joint avant de monter le module suivant : 6 boulons par joint, 37 joints. Entre deux hexagones, les têtes de boulon vont dans le module supérieur ; entre un hexagone et un pentagone, dans l'hexagone.
4. Vissez les parois latérales et les angles au plancher.

#### 7. Portes, fenêtres à l'italienne, panneaux intérieurs

1. Encastrez les charnières piano dans le bois : 2 par porte sur le bord extérieur, 1 par fenêtre à l'italienne sur le bord supérieur.
2. Posez les loquets, les verrous de sol et les vérins à gaz. Les portes s'ouvrent à 120°, les fenêtres à l'italienne à 90°.
3. Posez les panneaux intérieurs depuis l'intérieur. Ils couvrent les têtes de boulon, ils se posent donc en dernier.

#### 8. Empêchez l'eau d'entrer

Posez le joint bulbe autour des portes et des fenêtres à l'italienne, les bords en aluminium relevés et les gargouilles au-dessus d'elles, et scellez
les joints indiqués dans la nomenclature. Peignez ou protégez tout le bois exposé.

### Conseils de Pro

- Refendez tous les montants d'une même section en une seule fois, pour ne régler la scie qu'une fois
- Coupez une pièce d'essai de chaque sorte et vérifiez-la contre sa voisine avant de couper la série
- Repérez chaque pièce et chaque module au fur et à mesure : les pièces gauches et droites ne sont pas interchangeables

### Ressources

- [Compound Miter Saw Calculator](https://jansson.us/jcompound.html)

## 📁 Structure du Projet

```
Thiosphere-Open-Source-Repo/
├── README.md                    # Ce fichier (Anglais)
├── README.de.md                 # Documentation en Allemand
├── README.es.md                 # Documentation en Espagnol
├── README.fr.md                 # Documentation en Français
├── README.sv.md                 # Documentation en Suédois
├── README.fi.md                 # Documentation en Finnois
├── LICENSE.md                   # Licence Hardware Open Source de CERN v2
├── thiosphere-design-document.md # Documentation complète de design
├── Bill_of_Materials_v.0.1.csv  # Liste des matériaux
├── src/                         # Fichiers source
│   ├── thiosphere.step          # STEP
│   ├── thiosphere-cut-list.md
│   ├── thiosphere-bom.csv
│   ├── thiosphere_0.01.step     # Modèle CAD (format STEP)
│   └── thiosphere-fine.stl      # Modèle 3D (format STL)
├── _media/                      # Images et médias
└── docs/                        # Documentation supplémentaire
```

## 🤝 Contribuer

Nous accueillons les contributions au projet Thiosphere ! Veuillez lire nos directives de contribution :

1. **Forker le repository**
2. **Créer une branche de fonctionnalité** (`git checkout -b feature/amazing-feature`)
3. **Commiter vos changements** (`git commit -m 'Add some amazing feature'`)
4. **Pousser vers la branche** (`git push origin feature/amazing-feature`)
5. **Ouvrir une Pull Request**

### Directives de Contribution

- Suivre les exigences de la Licence Hardware Open Source de CERN v2
- Documenter toutes les modifications de manière exhaustive
- Inclure une Liste des Matériaux mise à jour si les changements affectent les matériaux
- Tester vos modifications avant de soumettre
- Fournir une documentation claire pour toute nouvelle fonctionnalité

## 📄 Licence

Ce projet est sous licence **Licence Hardware Open Source de CERN Version 2 - Fortement Réciproque**. Voir le fichier [LICENSE.md](LICENSE.md) pour les détails.

## 🔗 Liens

- **Site Web** : [https://thiosphere.org](https://thiosphere.org)
- **Document de Design** : [thiosphere-design-document.md](thiosphere-design-document.md)
- **Liste des Matériaux** : [thiosphere-bom.csv](src/thiosphere-bom.csv)
- **Modèles CAD** : [src/](src/)

## 🙏 Remerciements

- CERN pour la Licence Hardware Open Source
- La communauté du hardware open source
- Tous les contributeurs et constructeurs qui ont aidé à développer le Thiosphere

---

**Thiospheres - Domus Opus Est** (le travail de l'abri ne finit jamais).

*"Nous avons formaté notre monde pour les voitures, mais nous avons peu d'autre chose pour utiliser tout cet espace que nous avons cédé à ces machines."*

---

*Ce projet est créé et sponsorisé par [thios.co](https://thios.co)*
