# Thiosphere - Modular Open Source Shelters

[![CERN Open Hardware License v2](https://img.shields.io/badge/License-CERN%20OHL%20v2%20Strongly%20Reciprocal-blue.svg)](LICENSE.md)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-green.svg)](https://www.oshwa.org/)
[![Documentation](https://img.shields.io/badge/Documentation-Complete-brightgreen.svg)](docs/)

[🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇸🇪 Svenska](README.sv.md) | [🇫🇮 Suomi](README.fi.md)

---

# Modular Open Source Shelters

We have formatted our world for cars, yet have little else to make use of all that space we have given over to these machines. A Thiosphere™ is created to fill that void with a purpose and beauty that defines its bold and efficient design. It is Open Source Hardware that anyone can build and modify to their own needs.

## Introduction

One thiosphere is made from the fewest number of parts possible, yet resulting in a strong, light and roomy, modular shelter that only takes up 1/2 of a parking spot. It is flat packable and can be assembled with common tools. It is modular so you can create an endless number of structures, from a simple shelter to a complex office. It is both functional and beautiful, and designed to be a second place for life to flourish - whatever, and wherever those requirements are.

![Thiosphere Basics](_media/football.png)
![Thiosphere Basics](_media/basics.png)
![Thiosphere Flattened View](_media/flatten.png)

### Open Source Hardware License

Understanding Our Open Hardware License
The CERN Open Hardware License (Version 2 - Strongly Reciprocal) ensures that:

- All designs and modifications must be shared openly
- Commercial use is permitted with proper attribution
- Modified versions must be shared under the same license
- Original creators must be credited
- Documentation must be provided for all changes

![Thiosphere Scale](_media/module.png)
![Thiosphere Scale](_media/scale.png)

## The Advantages

- **Built Strong**: Spherical geometry = maximum strength, minimum material
- **Stays Cool**: Natural convection keeps the environment stable inside
- **Fits Right In**: Designed for existing parking spaces - no modifications needed
- **Easy to Build**: Simple geometry means you can make it locally with basic tools

## What's a Thios?

> The number two in Greek is written as "δύο" and pronounced with a soft "th" sound (thío), rather than the hard "d" one might expect. This "thio" prefix perfectly describes the dual-sphere design of the Thiosphere™, a second place for life.

## Quick Start

### 📋 Prerequisites

- Basic woodworking skills
- Access to standard tools (see Construction Guide)
- Understanding of the CERN Open Hardware License

### 🛠️ Getting Started

1. **Review Documentation**: Start with the [Design Document](thiosphere-design-document.md)
2. **Check Materials**: Review the [Bill of Materials](src/thiosphere-bom.csv)
3. **Understand License**: Read the [CERN Open Hardware License](LICENSE.md)
4. **Start Building**: Follow the Construction Guide below

## Construction Guide

> **Where these numbers come from.** Every figure below comes from the current CAD model, the one in
> [`src/thiosphere.step`](src/thiosphere.step) (23 December 2026). The full part list is in the
> [cut list](src/thiosphere-cut-list.md) and the [bill of materials](src/thiosphere-bom.csv). The older
> [Design Document](thiosphere-design-document.md), [Bill of Materials v0.1](Bill_of_Materials_v.0.1.csv) and
> `src/thiosphere_0.01.step` describe earlier designs.

> **Before you build.** The cut and joint limits are provisional until one hexagon and one joint have been
> cut and bolted at full size. The model has no wind or towing load calculation: have an engineer check the
> fixings before the dome stands outside or travels.

### At a Glance

| | |
|---|---|
| Length, door end to door end | 94 15/16 in (2410.6 mm) |
| Width, side wall to side wall | 92 15/16 in (2361.0 mm) |
| Height, deck top to crown | 76 3/4 in (1949.3 mm) |
| Floor deck, length x width | 91 1/2 x 67 3/8 in (2325 x 1712 mm) |
| Module edge at the joint | 18 7/8 in (480.2 mm) |
| Wall | 5 in: 1/4 skin, 4 1/2 frame, 1/4 skin |
| Modules | **22**, plus the floor deck |
| Weight, wood and plywood only | 699 lb (317 kg) |
| Heaviest module | 39 lb (18 kg) |

### The Modules

| Module | Count |
|---|---:|
| Plain hexagon | 8 |
| Door (2 left, 2 right) | 4 |
| Side wall | 2 |
| Pentagon, fixed | 2 |
| Pentagon, awning | 2 |
| Corner (2 left, 2 right) | 4 |
| **Total** | **22** |

16 modules are bolted to each other. The 4 doors and 2 awnings hang on hinges.

### What You'll Need

**Wood**

- **56** 2x4 boards, 8 ft long (true size 1 1/2 x 3 1/2 in). 38 are ripped into strips, 18 are cut whole.
- **20** 4x8 ft sheets of 1/4 in plywood for the 22 outer and 22 inner panels. Careful nesting by hand can save sheets (12 is the minimum by area).
- **2** 4x8 ft sheets of 3/4 in plywood for the floor deck.

**Screws and bolts**

| Item | Qty |
|---|---:|
| M6 x 80 countersunk socket screw, with 3/4 in flange tee nut | 222 of each |
| #8 x 3 in bugle-head wood screw | 584 |
| #8 x 3 in trim-head wood screw (sides to each other) | 384 |
| #8 x 1-1/4 in pan-head wood screw with 9/16 in sealing washer (panels) | 1320 |
| #6 x 3/4 in stainless flat-head wood screw (hinges) | 120 |
| #8 x 3 in / #8 x 2 in flat-head deck screw (floor) | 80 / 102 |
| 1/4 in flat-head structural screw, 3 / 4 / 5 in long | 12 of each |
| 1/2 x 6-1/2 in hex bolt, lock nut and washers (trailer) | 6 |

**Doors, awnings and water**

10 stainless piano hinges (12 in), 4 gas struts, 2 door latches, 2 floor bolts, 6 turn bars, 2 awning spouts,
10 lengths of 3/4 in aluminium angle, 42 ft of EPDM bulb seal and 8 ft of sealant joint. Sizes are in the
[bill of materials](src/thiosphere-bom.csv).

**Tools**

- Table saw with a tilting thin-kerf blade
- Compound miter saw with a stop block
- Drill/driver, and a drill press if you have one; 5/16 in bit and 7/8 in Forstner bit
- Router or chisel for the hinge pockets
- Bar clamps and ratchet straps, bevel gauge, square, steel rule, level
- Safety glasses, hearing protection, dust mask

### Step-by-Step Build

#### 1. Rip the strips

A module side is three layers: outer rail, two end cleats, inner rail. There are three strip sections.
The wide face always goes toward the outer panel.

| Side | Blade tilt | Wide / narrow face | Boards to rip | Sides to make |
|---|---:|---|---:|---:|
| Hex (between two hexagons) | 20.9° | 2 in / 1 3/8 in (50.0 / 35.5 mm) | 10 | 42 |
| HexPent (hexagon side of a pentagon joint) | 18.7° | 1 7/8 in / 1 3/8 in (48.3 / 35.4 mm) | 18 | 44 |
| Pent (pentagon module) | 18.7° | 1 15/16 in / 1 7/16 in (49.2 / 36.3 mm) | 10 | 40 |

#### 2. Cut rails and cleats

Both ends of a rail have the same compound cut, mirrored. Lengths are on the sloped edge, outward face.

| Side | Miter / blade tilt | Outer rail | Inner rail | Cleat |
|---|---|---|---|---|
| Hex | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/8 in (454.3 mm) | 4 1/16 in (103.5 mm) |
| HexPent | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 3 15/16 in (99.7 mm) |
| Pent | 36° / 0° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 4 in (101.6 mm) |

Doors, side walls, corners and awnings have their own shorter and longer pieces. Their long edges are built
from pieces stacked and joined, not from one long rail. Take every one of these sizes from the
[cut list](src/thiosphere-cut-list.md) and check their end cuts against the STEP model.

#### 3. Drill and make the sides

1. Drill the bolt holes (5/16 in, square to the sloped face) and their 7/8 in pockets.
2. Drill the pilot holes for the cleat screws and the corner screws.
3. Stack outer rail, two cleats and inner rail; fix each end with #8 x 3 in bugle-head screws. A finished side is 4 1/2 in thick.

#### 4. Build the modules

1. Lay the sides in a ring on a flat bench, outward faces down. Hexagon frames alternate Hex and HexPent sides.
2. Clamp each corner shut and drive the #8 x 3 in trim-head screws. Do this before any panel goes on.
3. Check: a hexagon measures 32 3/4 in (831.8 mm) across the flats, all three ways; a pentagon's five diagonals are 30 9/16 in (777.0 mm).
4. Fit the outer panels on the bench (not the side walls'). Where a panel laps over the one below, the lap is 1 in. Screw with the washered pan-head screws, at most 6 9/16 in apart.

#### 5. Build the floor deck

Rim and joists are 2x4 on edge; the finished deck is 4 1/4 in thick. Set it on the trailer (bolted) or on
2x4 skids, then lay the two 3/4 in plywood halves.

#### 6. Raise and bolt

1. Fix the side-wall sole plates to the deck.
2. Raise bottom to top: side walls, corners, then the hexagons and pentagons above. Brace each one.
3. Bolt each joint before the next module goes up: 6 bolts per joint, 37 joints. Between two hexagons the bolt heads go in the upper module; between a hexagon and a pentagon, in the hexagon.
4. Screw the side walls and corners to the deck.

#### 7. Doors, awnings, inner panels

1. Let the piano hinges into the wood: 2 per door on the outer edge, 1 per awning on the top edge.
2. Fit the latches, floor bolts and gas struts. Doors open to 120°, awnings to 90°.
3. Fit the inner panels from inside. They cover the bolt heads, so they go on last.

#### 8. Keep water out

Fit the bulb seal round the doors and awnings, the turned-up aluminium edges and spouts above them, and seal
the joints listed in the bill of materials. Paint or seal all exposed wood.

### Pro Tips

- Rip all boards of one section in one go, so the saw is set once
- Cut one test piece of every kind and check it on its neighbor before you cut the batch
- Mark every part and module as you make it: left and right pieces are not interchangeable

### Resources

- [Compound Miter Saw Calculator](https://jansson.us/jcompound.html)

## 📁 Project Structure

```
Thiosphere-Open-Source-Repo/
├── README.md                    # This file (English)
├── README.de.md                 # German documentation
├── README.es.md                 # Spanish documentation
├── README.fr.md                 # French documentation
├── README.sv.md                 # Swedish documentation
├── README.fi.md                 # Finnish documentation
├── LICENSE.md                   # CERN Open Hardware License v2
├── thiosphere-design-document.md # Complete design documentation
├── Bill_of_Materials_v.0.1.csv  # Materials list
├── src/                         # Source files
│   ├── thiosphere.step          # STEP
│   ├── thiosphere-cut-list.md
│   ├── thiosphere-bom.csv
│   ├── thiosphere_0.01.step     # CAD model (STEP format)
│   └── thiosphere-fine.stl      # 3D model (STL format)
├── _media/                      # Images and media
└── docs/                        # Additional documentation
```

## 🤝 Contributing

We welcome contributions to the Thiosphere project! Please read our contributing guidelines:

1. **Fork the repository**
2. **Create a feature branch** (`git checkout -b feature/amazing-feature`)
3. **Commit your changes** (`git commit -m 'Add some amazing feature'`)
4. **Push to the branch** (`git push origin feature/amazing-feature`)
5. **Open a Pull Request**

### Contribution Guidelines

- Follow the CERN Open Hardware License v2 requirements
- Document all modifications thoroughly
- Include updated Bill of Materials if changes affect materials
- Test your modifications before submitting
- Provide clear documentation for any new features

## 📄 License

This project is licensed under the **CERN Open Hardware License Version 2 - Strongly Reciprocal**. See the [LICENSE.md](LICENSE.md) file for details.

## 🔗 Links

- **Website**: [https://thiosphere.org](https://thiosphere.org)
- **Design Document**: [thiosphere-design-document.md](thiosphere-design-document.md)
- **Bill of Materials**: [thiosphere-bom.csv](src/thiosphere-bom.csv)
- **CAD Models**: [src/](src/)

## 🙏 Acknowledgments

- CERN for the Open Hardware License
- The open source hardware community
- All contributors and builders who have helped develop the Thiosphere

---

**Thiospheres - Domus Opus Est** (the work of shelter never ends).

*"We have formatted our world for cars, yet have little else to make use of all that space we have given over to these machines."*

---

*This project is created and sponsored by [thios.co](https://thios.co)*
