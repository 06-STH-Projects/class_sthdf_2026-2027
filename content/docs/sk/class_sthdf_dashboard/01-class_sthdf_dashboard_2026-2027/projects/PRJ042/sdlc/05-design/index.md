---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "9919f8e2-4602-40ee-b9c6-2a36bd8d2dda"
dao: "class_sthdf_dashboard"
title: "05 design"
description: "PRJ042 Nightjar – interaktívny vták bez klietky, ktorý odpovedá na pískanie"
author: "Ondrej Špánik"
authors:
  - "Ondrej Špánik"
  - "Aymeric Portal"
category: "project"
type: "sdlc"
priority: ""
tags: ["sthdf", "sdlc", "nightjar", "prj042"]
locale: "sk"
created: "2026-12-07 14:45"
modified: "2026-12-07 14:45"
status: "published"
privacy: "public"
rights_holder_content: "Ondrej Špánik, Aymeric Portal"
rights_holder_system: "CAA / KNIFE / LetItGrow"
license: "CC-BY-NC-SA-4.0"
disclaimer: "Use at your own risk. Methods provided as-is; participation is voluntary and context-aware."
copyright: "© 2026 Ondrej Špánik, Aymeric Portal"
origin_repo: "iairu/PRJ-042-Documentation"
origin_repo_url: "https://github.com/iairu/PRJ-042-Documentation"
origin_commit: "a294c86"
origin_branch: "main"
origin_system: "CAA"
origin_author: "Ondrej Špánik"
origin_imported_from: "https://knifes.nightjar.gift"
origin_import_date: "2026-12-07"
fm_reserved1: ""
fm_reserved2: ""
sidebar_position: 5
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# 05-Design

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

- [Prototypy / dizajn – tlačidlo, pískanie, mriežka, nabíjací port](./prototype.md)
- [Návrh riešenia a požiarna bezpečnosť (7Ds D4)](./safety-design.md)

**Navigation:** [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)

## Value stream

```mermaid
flowchart LR
  A["Používateľ podrží<br/>tlačidlo"] --> B["Vták počúva"] --> C["Používateľ zapíska"] --> D["Rozpoznanie<br/>pískania"] --> E["Vták odpovie<br/>hlasom druhu"] --> F["Zážitok:<br/>vták bez klietky"]
  E -. "tlačidlo stále držané" .-> B
```

## Telo vtáka

Telo je zároveň rozhranie: žiadny displej, žiadna aplikácia. Viditeľné sú len otvory na reproduktor a
mikrofón, kolík tlačidla a otvor na USB.

![3D tlač – telo vtáka](../../presentation/img/slide-05-print.jpg)

| Prvok | Návrh |
|---|---|
| Veľkosť | 1,2× skutočnej veľkosti lelka (zámerne „bucľatý“, aby sa zmestila elektronika) |
| USB | otvor na nabíjanie a dáta |
| Tlačidlo | kolík tlačidla napájania vyvedený z tela |
| Zvuk | otvory na reproduktor a mikrofón |
| Delenie | dve polovice; v drevenej edícii spojené bukovými kolíkmi, rozoberateľné na servis |

| | |
|---|---|
| ![Model – pravý bok, vrch a spodok](../../img/bird_v2_colored_sides_top_base.jpg) | ![Model – vnútro pravej polovice s dielmi](../../img/bird_v2_colored_inside_right_half.jpg) |
| ![Kapsy – ľavá polovica (v16)](../../img/nightjar_v16_pockets_left.png) | ![Kapsy – pravá polovica (v16)](../../img/nightjar_v16_pockets_right.png) |

![Lelek – model krytu](../../img/iso_front_left.png)

## Návrhové princípy

1. **Elektronika v strede hmoty** – kapsy zvnútra do oboch polovíc, vonkajší tvar zvonku; steny ≥ 6,4 mm.
2. **Veľkosť z materiálu** – vták je taký veľký, aký sa zmestí do kúpiteľného hranola 60 × 120 mm.
3. **Nula v pokoji** – pustené tlačidlo znamená, že nič neodoberá.
4. **Servis** – polovice sa dajú rozobrať, firmvér sa nahráva cez USB.
5. **Telo je rozhranie** – tlačidlo a otvory sú súčasťou vtáka, žiadna elektronika navonok.
6. **Vrstvy bezpečnosti** – pri Li-ion článku v dreve viac nezávislých bariér ([podrobne](./safety-design.md)).

## Vývoj dosky

| Verzia | Dátum | Čo sa zmenilo |
|---|---|---|
| v1 – v4 | 27. 9. | doska zmenšená na pás 89,4 × 27,9 mm do brucha vtáka; LiPo + TP4056 |
| v5 | 28. 9. | diely z TME, SPICE modely, pohľad breadboardu |
| v6 | 1. 10. | tlačidlo v napájacej vetve – nula v pokoji bez firmvéru, 13 → 4 súčiastky |
| v7 | 3. 10. | lacnejšie súčiastky zo SK / CZ obchodov |
| v8 | 5. 10. | tepelná poistka |
| v9 – v10 | 12. 10. | ESP32 + mikrofón MAX9814: hrá len pri tlačidle **a** pískaní |
| v11 – v13 | 12. 10. | len nevyhnutné súčiastky; mikrofón vypnutý počas hrania |
| v14 – v15 | 15. 10. | diely objednateľné v SK / CZ; nabíjanie s trvalo pripojeným článkom |
| v16 | 16. 10. | Seeed XIAO ESP32-S3 + MAX98357A + INMP441 namiesto DFPlayera a TP4056 |
| v18 | 7. 11. | prvý funkčný breadboard |
| micro:bit | 25. 11. | micro:bit V2 namiesto modulárnej zostavy |

| | |
|---|---|
| ![Schéma v13](../../img/v13_schematic.png) | ![Schéma v16](../../img/v16FULL_schematic.png) |
| ![Breadboard v16](../../img/v16FULL_breadboard.png) | ![DPS v16](../../img/pcb_v16FULL.png) |

## Návrh rozpoznávania pískania

| Parameter | Hodnota |
|---|---|
| Vzorkovacia frekvencia | 16 000 Hz, mono |
| Veľkosť FFT / posun | 512 / 160 (10 ms) |
| Mel pásma | 64, 100 – 8 000 Hz |
| Dynamický rozsah | 80 dB, normalizácia na [−1, +1] |
| Model | DS-CNN V4, 46,9 k parametrov, 2,33 M MAC |
| Veľkosť | ~54 KiB INT8, ~38 KiB špičkové aktivácie |
| Rozhodovanie | prah + N-okenný debounce |

## Používateľské správanie

```mermaid
stateDiagram-v2
  [*] --> Necinnost
  Necinnost --> Pocuvanie: držať tlačidlo
  Pocuvanie --> Odpoved: pískanie rozpoznané
  Odpoved --> Pauza: odpoveď dohrala
  Pauza --> Pocuvanie: tlačidlo stále držané
  Pocuvanie --> Necinnost: pustiť tlačidlo
  Odpoved --> Necinnost: pustiť tlačidlo
  Pauza --> Necinnost: pustiť tlačidlo
```
