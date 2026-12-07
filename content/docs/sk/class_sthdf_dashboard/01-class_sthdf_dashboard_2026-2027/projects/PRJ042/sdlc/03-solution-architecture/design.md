---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "e6df6f34-33fc-40f1-ba9f-baeeadc56c46"
dao: "class_sthdf_dashboard"
title: "design"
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
sidebar_position: 1
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Solution design (doska v13)

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/diagram-architektury](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/diagram-architektury)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

## Bloková schéma (v13)

![Architektúra v13](../../img/architecture-v13.svg)

| Blok | Úloha | Súčiastka |
|---|---|---|
| Zdroj | 3,7 V pre všetko | LiPo GeB 503035 500 mAh s ochranou (J1) |
| Nabíjanie | nabíja článok v tele | TP4056 micro-USB, R_PROG 3,3 kΩ = 0,36 A; port pod chvostom |
| Ochrana | trvalo odpojí pri prehriatí | F1 tepelná poistka 77 °C |
| Tlačidlo | hlavný vypínač + vstup používateľa | SW1 12 × 12 mm v batériovej vetve, stláča ho drevená hlavica |
| Tlmenie špičiek | zásobuje zosilňovač | C1 470 µF 16 V |
| 3,3 V | napájanie ESP32-S3 a mikrofónu | U3 MCP1700 + C3 1 µF |
| Mozog | rozpozná pískanie, riadi prehrávač a mikrofón | ESP32-S3 N8R2 vývojová doska (J2) |
| Ucho | zvuk z okolia | MAX9814 s AGC (J3), napájaný z GPIO6 |
| Spínač prehrávača | pripojí zem prehrávača | Q1 IRLB4030 (low-side) + R5 100 kΩ |
| Prehrávač | MP3 + zosilňovač, hrá po zapnutí | DFPlayer Pro DFR0768 (U2) |
| Reproduktor | zvuk | 40 mm 8 Ω 0,5 W (LS1) cez R1 ∥ R2 = 5 Ω |

## Schéma zapojenia

![Schéma v13](../../img/v13_schematic.png)

### Piny ESP32-S3

| Plôška J2 | Pin ESP32-S3 | Signál | Poznámka |
|---|---|---|---|
| 3V3 | 3V3 | napájanie | z U3 |
| GND | GND | zem | |
| MICPWR | GPIO6 | napájanie mikrofónu | LOW počas hrania |
| MIC | GPIO4 (ADC1) | zvuk z mikrofónu | MAX9814 v kľude ≈ 1,25 V |
| CTRL | GPIO5 | gate Q1 | HIGH = prehrávač má zem a hrá; R5 drží LOW pri štarte |

| DFPlayer Pro pin | Pripojené na |
|---|---|
| VIN | VSW (za tlačidlom) |
| GND | drain Q1 |
| L+ / L− | R1 ∥ R2 → reproduktor + / reproduktor − |

### v13L (napájanie z USB)

![Schéma v13L](../../img/v13L_schematic.png)

- Bez článku, nabíjačky, F1, U3 a C3; 5 V z pinu 5V vývojovej dosky (prepojka IN-OUT) ide cez tlačidlo do VIN prehrávača.
- R1 – R4 (2 + 2 × 10 Ω) pri 5 V; **R6 680 Ω / R7 1 kΩ** z VSW na EN: držané tlačidlo → EN ≈ 3,0 V (beží), pustené → EN ≈ 0,3 V (reset).

## Stavový automat firmvéru (`whistle.ino`)

| Stav | Vstup | Akcia | Ďalší stav |
|---|---|---|---|
| OFF | tlačidlo pustené | nič nemá napätie (v13L: ESP32-S3 v resete) | BOOT po stlačení |
| BOOT | stlačené tlačidlo | štart ESP32-S3 (≈ 0,3 s), CTRL = LOW, mikrofón zapnúť, 200 ms ustálenie | LISTEN |
| LISTEN | bloky 32 ms z mikrofónu | Goertzel 906–3500 Hz, tonalita > 0,45, úroveň nad prahom | WHISTLE pri 8 tonálnych blokoch za sebou |
| WHISTLE | – | mikrofón vypnúť (GPIO6 LOW), CTRL = HIGH | PLAY |
| PLAY | – | prehrávač štartuje (≈ 1 s) a hrá 6 s; po 7 s CTRL = LOW | SETTLE |
| SETTLE | – | mikrofón zapnúť, 200 ms | LISTEN |
| (ktorýkoľvek) | tlačidlo pustené | všetko bez napätia do 0,2 ms (v13L: reset do 1,6 ms) | OFF |

Firmvér: [Code Structure](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/struktura-kodu). Časy sú odhady, nie merania ([KNIFE-013](https://knifes.nightjar.gift/sk/knifes/knife-013/)).

**Navigation:** [⬆️ Solution Architecture](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
