# Thiosphere - Refugios Modulares de Código Abierto

[![CERN Open Hardware License v2](https://img.shields.io/badge/License-CERN%20OHL%20v2%20Strongly%20Reciprocal-blue.svg)](LICENSE.md)
[![Open Source Hardware](https://img.shields.io/badge/Open%20Source-Hardware-green.svg)](https://www.oshwa.org/)
[![Documentation](https://img.shields.io/badge/Documentation-Complete-brightgreen.svg)](docs/)

[🇺🇸 English](README.md) | [🇩🇪 Deutsch](README.de.md) | [🇪🇸 Español](README.es.md) | [🇫🇷 Français](README.fr.md) | [🇸🇪 Svenska](README.sv.md) | [🇫🇮 Suomi](README.fi.md)

---

# Refugios Modulares de Código Abierto

Hemos formateado nuestro mundo para los automóviles, pero tenemos poco más para aprovechar todo ese espacio que hemos cedido a estas máquinas. Un Thiosphere™ se crea para llenar ese vacío con un propósito y belleza que define su diseño audaz y eficiente. Es Hardware de Código Abierto que cualquiera puede construir y modificar según sus propias necesidades.

## Introducción

Un thiosphere está hecho con el menor número posible de piezas, pero resulta en un refugio modular fuerte, ligero y espacioso que solo ocupa 1/2 de una plaza de estacionamiento. Es empaquetable plano y se puede ensamblar con herramientas comunes. Es modular para que puedas crear un número infinito de estructuras, desde un refugio simple hasta una oficina compleja. Es tanto funcional como hermoso, y está diseñado para ser un segundo lugar donde la vida pueda florecer - sea lo que sea y donde sea que estén esos requisitos.

![Conceptos Básicos del Thiosphere](_media/football.png)
![Conceptos Básicos del Thiosphere](_media/basics.png)
![Vista Aplanada del Thiosphere](_media/flatten.png)

### Licencia de Hardware de Código Abierto

Entendiendo Nuestra Licencia de Hardware Abierto
La Licencia de Hardware Abierto de CERN (Versión 2 - Fuerte Recíproca) asegura que:

- Todos los diseños y modificaciones deben compartirse abiertamente
- Se permite el uso comercial con la atribución apropiada
- Las versiones modificadas deben compartirse bajo la misma licencia
- Los creadores originales deben ser acreditados
- Se debe proporcionar documentación para todos los cambios

![Escala del Thiosphere](_media/module.png)
![Escala del Thiosphere](_media/scale.png)

## Las Ventajas

- **Construido Fuerte**: Geometría esférica = máxima resistencia, mínimo material
- **Se Mantiene Fresco**: La convección natural mantiene el ambiente estable adentro
- **Encaja Perfectamente**: Diseñado para espacios de estacionamiento existentes - no se necesitan modificaciones
- **Fácil de Construir**: Geometría simple significa que puedes hacerlo localmente con herramientas básicas

## ¿Qué es un Thios?

> El número dos en griego se escribe como "δύο" y se pronuncia con un sonido suave "th" (thío), en lugar del "d" duro que uno podría esperar. Este prefijo "thio" describe perfectamente el diseño de doble esfera del Thiosphere™, un segundo lugar para la vida.

## Inicio Rápido

### 📋 Prerrequisitos

- Habilidades básicas de carpintería
- Acceso a herramientas estándar (ver Guía de Construcción)
- Comprensión de la Licencia de Hardware Abierto de CERN

### 🛠️ Primeros Pasos

1. **Revisar Documentación**: Comienza con el [Documento de Diseño](thiosphere-design-document.md)
2. **Verificar Materiales**: Revisa la [Lista de Materiales](src/thiosphere-bom.csv)
3. **Entender la Licencia**: Lee la [Licencia de Hardware Abierto de CERN](LICENSE.md)
4. **Comenzar a Construir**: Sigue la Guía de Construcción abajo

## Guía de Construcción

> **De dónde salen estas cifras.** Todos los valores de abajo proceden del modelo CAD actual, el que está en
> [`src/thiosphere.step`](src/thiosphere.step) (23 de diciembre de 2026). La lista completa de piezas está en la
> [lista de cortes](src/thiosphere-cut-list.md) y en la [lista de materiales](src/thiosphere-bom.csv). El antiguo
> [Documento de Diseño](thiosphere-design-document.md), la [Lista de Materiales v0.1](Bill_of_Materials_v.0.1.csv) y
> `src/thiosphere_0.01.step` describen diseños anteriores.

> **Antes de construir.** Los límites de corte y de unión son provisionales hasta que se hayan cortado y atornillado
> a tamaño real un hexágono y una unión. El modelo no tiene cálculo de cargas de viento ni de remolque: haz que un ingeniero revise las
> fijaciones antes de dejar la cúpula a la intemperie o transportarla.

### De un Vistazo

| | |
|---|---|
| Longitud, de extremo de puerta a extremo de puerta | 94 15/16 in (2410.6 mm) |
| Anchura, de pared lateral a pared lateral | 92 15/16 in (2361.0 mm) |
| Altura, de la cara superior de la plataforma a la coronación | 76 3/4 in (1949.3 mm) |
| Plataforma de suelo, largo x ancho | 91 1/2 x 67 3/8 in (2325 x 1712 mm) |
| Arista del módulo en la unión | 18 7/8 in (480.2 mm) |
| Pared | 5 in: 1/4 revestimiento, 4 1/2 bastidor, 1/4 revestimiento |
| Módulos | **22**, más la plataforma de suelo |
| Peso, solo madera y contrachapado | 699 lb (317 kg) |
| Módulo más pesado | 39 lb (18 kg) |

### Los Módulos

| Módulo | Cantidad |
|---|---:|
| Hexágono simple | 8 |
| Puerta (2 izquierdas, 2 derechas) | 4 |
| Pared lateral | 2 |
| Pentágono, fijo | 2 |
| Pentágono, ventana proyectante | 2 |
| Esquina (2 izquierdas, 2 derechas) | 4 |
| **Total** | **22** |

16 módulos van atornillados entre sí. Las 4 puertas y las 2 ventanas proyectantes cuelgan de bisagras.

### Lo que Necesitarás

**Madera**

- **56** montantes 2x4 de 8 ft de largo (medida real 1 1/2 x 3 1/2 in). 38 se cortan al hilo en listones, 18 se cortan enteros.
- **20** tableros 4x8 ft de contrachapado de 1/4 in para los 22 paneles exteriores y los 22 interiores. Un anidado cuidadoso a mano puede ahorrar tableros (12 es el mínimo por superficie).
- **2** tableros 4x8 ft de contrachapado de 3/4 in para la plataforma de suelo.

**Tornillos y pernos**

| Artículo | Cant. |
|---|---:|
| Tornillo M6 x 80 de cabeza avellanada con hueco hexagonal, con tuerca de púas con brida de 3/4 in | 222 de cada |
| Tornillo para madera #8 x 3 in de cabeza de trompeta | 584 |
| Tornillo para madera #8 x 3 in de cabeza reducida (lados entre sí) | 384 |
| Tornillo para madera #8 x 1-1/4 in de cabeza alomada con arandela de estanqueidad de 9/16 in (paneles) | 1320 |
| Tornillo para madera #6 x 3/4 in de acero inoxidable de cabeza plana (bisagras) | 120 |
| Tornillo para tarima #8 x 3 in / #8 x 2 in de cabeza plana (suelo) | 80 / 102 |
| Tornillo estructural de cabeza plana de 1/4 in, 3 / 4 / 5 in de largo | 12 de cada |
| Perno hexagonal de 1/2 x 6-1/2 in, tuerca autoblocante y arandelas (remolque) | 6 |

**Puertas, ventanas proyectantes y agua**

10 bisagras de piano de acero inoxidable (12 in), 4 pistones de gas, 2 pestillos de puerta, 2 pasadores de suelo, 6 retenedores giratorios, 2 desagües de ventana,
10 tramos de ángulo de aluminio de 3/4 in, 42 ft de junta de burbuja de EPDM y 8 ft de junta de sellador. Las medidas están en la
[lista de materiales](src/thiosphere-bom.csv).

**Herramientas**

- Sierra de mesa con hoja inclinable de corte fino
- Ingletadora compuesta con tope
- Taladro atornillador, y un taladro de columna si lo tienes; broca de 5/16 in y broca Forstner de 7/8 in
- Fresadora o formón para los rebajes de las bisagras
- Sargentos y cinchas de trinquete, falsa escuadra, escuadra, regla de acero, nivel
- Gafas de seguridad, protección auditiva, mascarilla antipolvo

### Construcción Paso a Paso

#### 1. Corta al hilo los listones

Un lado de módulo tiene tres capas: listón exterior, dos tacos de extremo, listón interior. Hay tres secciones de listón.
La cara ancha siempre va hacia el panel exterior.

| Lado | Inclinación de la hoja | Cara ancha / estrecha | Montantes a cortar al hilo | Lados a fabricar |
|---|---:|---|---:|---:|
| Hex (entre dos hexágonos) | 20.9° | 2 in / 1 3/8 in (50.0 / 35.5 mm) | 10 | 42 |
| HexPent (lado hexagonal de una unión con pentágono) | 18.7° | 1 7/8 in / 1 3/8 in (48.3 / 35.4 mm) | 18 | 44 |
| Pent (módulo pentagonal) | 18.7° | 1 15/16 in / 1 7/16 in (49.2 / 36.3 mm) | 10 | 40 |

#### 2. Corta listones y tacos

Los dos extremos de un listón tienen el mismo corte compuesto, en espejo. Las longitudes se miden en el borde inclinado, cara exterior.

| Lado | Inglete / inclinación de la hoja | Listón exterior | Listón interior | Taco |
|---|---|---|---|---|
| Hex | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/8 in (454.3 mm) | 4 1/16 in (103.5 mm) |
| HexPent | 30° / 2.5° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 3 15/16 in (99.7 mm) |
| Pent | 36° / 0° | 18 7/8 in (480.2 mm) | 17 7/16 in (442.8 mm) | 4 in (101.6 mm) |

Las puertas, paredes laterales, esquinas y ventanas proyectantes tienen sus propias piezas más cortas y más largas. Sus aristas largas se forman
con piezas apiladas y unidas, no con un solo listón largo. Toma cada una de estas medidas de la
[lista de cortes](src/thiosphere-cut-list.md) y comprueba sus cortes de extremo con el modelo STEP.

#### 3. Taladra y monta los lados

1. Taladra los agujeros de los pernos (5/16 in, a escuadra con la cara inclinada) y sus cajeados de 7/8 in.
2. Taladra los agujeros piloto para los tornillos de los tacos y los tornillos de esquina.
3. Apila listón exterior, dos tacos y listón interior; fija cada extremo con tornillos #8 x 3 in de cabeza de trompeta. Un lado terminado mide 4 1/2 in de grosor.

#### 4. Construye los módulos

1. Coloca los lados en anillo sobre un banco plano, con las caras exteriores hacia abajo. Los bastidores hexagonales alternan lados Hex y HexPent.
2. Cierra cada esquina con un sargento y mete los tornillos #8 x 3 in de cabeza reducida. Hazlo antes de colocar cualquier panel.
3. Comprueba: un hexágono mide 32 3/4 in (831.8 mm) entre caras, en las tres direcciones; las cinco diagonales de un pentágono miden 30 9/16 in (777.0 mm).
4. Coloca los paneles exteriores en el banco (no los de las paredes laterales). Donde un panel solapa sobre el de abajo, el solape es de 1 in. Atornilla con los tornillos de cabeza alomada con arandela, separados como máximo 6 9/16 in.

#### 5. Construye la plataforma de suelo

El marco perimetral y las viguetas son 2x4 de canto; la plataforma terminada tiene 4 1/4 in de grosor. Ponla sobre el remolque (atornillada) o sobre
patines de 2x4 y después coloca las dos mitades de contrachapado de 3/4 in.

#### 6. Levanta y atornilla

1. Fija a la plataforma las soleras de las paredes laterales.
2. Levanta de abajo arriba: paredes laterales, esquinas y después los hexágonos y pentágonos de encima. Apuntala cada uno.
3. Atornilla cada unión antes de subir el siguiente módulo: 6 pernos por unión, 37 uniones. Entre dos hexágonos, las cabezas de los pernos van en el módulo superior; entre un hexágono y un pentágono, en el hexágono.
4. Atornilla las paredes laterales y las esquinas a la plataforma.

#### 7. Puertas, ventanas proyectantes, paneles interiores

1. Encastra las bisagras de piano en la madera: 2 por puerta en el borde exterior, 1 por ventana proyectante en el borde superior.
2. Coloca los pestillos, los pasadores de suelo y los pistones de gas. Las puertas abren hasta 120°, las ventanas proyectantes hasta 90°.
3. Coloca los paneles interiores desde dentro. Cubren las cabezas de los pernos, así que van al final.

#### 8. Que no entre el agua

Coloca la junta de burbuja alrededor de las puertas y ventanas proyectantes, los bordes de aluminio vueltos hacia arriba y los desagües encima de ellas, y sella
las uniones indicadas en la lista de materiales. Pinta o sella toda la madera expuesta.

### Consejos Profesionales

- Corta al hilo todos los montantes de una misma sección de una vez, para ajustar la sierra una sola vez
- Corta una pieza de prueba de cada tipo y compruébala con su vecina antes de cortar la serie
- Marca cada pieza y módulo a medida que los fabricas: las piezas izquierdas y derechas no son intercambiables

### Recursos

- [Compound Miter Saw Calculator](https://jansson.us/jcompound.html)

## 📁 Estructura del Proyecto

```
Thiosphere-Open-Source-Repo/
├── README.md                    # Este archivo (Inglés)
├── README.de.md                 # Documentación en Alemán
├── README.es.md                 # Documentación en Español
├── README.fr.md                 # Documentación en Francés
├── README.sv.md                 # Documentación en Sueco
├── README.fi.md                 # Documentación en Finlandés
├── LICENSE.md                   # Licencia de Hardware Abierto de CERN v2
├── thiosphere-design-document.md # Documentación completa de diseño
├── Bill_of_Materials_v.0.1.csv  # Lista de materiales
├── src/                         # Archivos fuente
│   ├── thiosphere.step          # STEP
│   ├── thiosphere-cut-list.md
│   ├── thiosphere-bom.csv
│   ├── thiosphere_0.01.step     # Modelo CAD (formato STEP)
│   └── thiosphere-fine.stl      # Modelo 3D (formato STL)
├── _media/                      # Imágenes y medios
└── docs/                        # Documentación adicional
```

## 🤝 Contribuir

¡Aceptamos contribuciones al proyecto Thiosphere! Por favor lee nuestras pautas de contribución:

1. **Hacer fork del repositorio**
2. **Crear una rama de características** (`git checkout -b feature/amazing-feature`)
3. **Hacer commit de tus cambios** (`git commit -m 'Add some amazing feature'`)
4. **Hacer push a la rama** (`git push origin feature/amazing-feature`)
5. **Abrir un Pull Request**

### Pautas de Contribución

- Seguir los requisitos de la Licencia de Hardware Abierto de CERN v2
- Documentar todas las modificaciones exhaustivamente
- Incluir Lista de Materiales actualizada si los cambios afectan materiales
- Probar tus modificaciones antes de enviar
- Proporcionar documentación clara para cualquier nueva característica

## 📄 Licencia

Este proyecto está licenciado bajo la **Licencia de Hardware Abierto de CERN Versión 2 - Fuerte Recíproca**. Ver el archivo [LICENSE.md](LICENSE.md) para detalles.

## 🔗 Enlaces

- **Sitio Web**: [https://thiosphere.org](https://thiosphere.org)
- **Documento de Diseño**: [thiosphere-design-document.md](thiosphere-design-document.md)
- **Lista de Materiales**: [thiosphere-bom.csv](src/thiosphere-bom.csv)
- **Modelos CAD**: [src/](src/)

## 🙏 Agradecimientos

- CERN por la Licencia de Hardware Abierto
- La comunidad de hardware de código abierto
- Todos los contribuyentes y constructores que han ayudado a desarrollar el Thiosphere

---

**Thiospheres - Domus Opus Est** (el trabajo del refugio nunca termina).

*"Hemos formateado nuestro mundo para los automóviles, pero tenemos poco más para aprovechar todo ese espacio que hemos cedido a estas máquinas."*

---

*Este proyecto es creado y patrocinado por [thios.co](https://thios.co)*
