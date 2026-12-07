---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "eef52640-0bbd-4399-9fd0-8d2c4bc14457"
dao: "class_sthdf_dashboard"
title: "safety design"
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
sidebar_position: 2
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Návrh riešenia a požiarna bezpečnosť

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d4-navrh/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d4-navrh/)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

> **Stav 2026-10-15 – doska v13 / v13L, kryt Nightjar v2.** História návrhu: [KNIFE blog](https://knifes.nightjar.gift/sk/knifes/).

Návrh riešenia a jeho štruktúra. Podrobnosti sú v [SDLC → Design](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/); tu je prehľad a **bezpečnostný návrh**.

## Štruktúra riešenia

![Architektúra v13](../../img/architecture-v13.svg)

| Vrstva | Riešenie | Podrobne |
|---|---|---|
| Mechanika | 2 polovice zo smrekového hranola 60 × 120, kapsy zvnútra (R4), tvar zvonku, 4 bukové kolíky, moridlo + vosk + lak | [Data Model](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/datovy-model) |
| Elektronika | tlačidlo v batériovej vetve, LiPo + TP4056 + F1, ESP32-S3 + MAX9814, Q1 → DFPlayer Pro → reproduktor | [Architecture](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/diagram-architektury) |
| Firmvér | Goertzelov detektor pískania, mikrofón vypnutý počas hrania, prehrávač spínaný zemou | [Code Structure](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/struktura-kodu) |
| Rozhranie | hlavica tlačidla na chrbte, pískanie, mriežka, micro-USB pod chvostom | [UI Mockups](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/navrhy-rozhrania) |
| Bezpečnosť | nižšie | [NFR](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/poziadavky/nefunkcne-poziadavky) |

![Pravá polovica s dielmi](../../img/inside_right_parts.png)

## Požiarna bezpečnosť – Li-ion článok v drevenom tele

Drevo je horľavé a Li-ion článok je jediná súčiastka, ktorá dokáže uvoľniť veľa energie naraz. Návrh preto
používa **viac nezávislých bariér** – žiadna jedna chyba nesmie viesť k požiaru:

1. **Chránený článok (GeB 503035 s ochranou)** – vstavaný obvod proti prebitiu, hlbokému vybitiu a skratu.
2. **Tepelná poistka F1 77 °C** v sérii s článkom – ak sa z akéhokoľvek dôvodu ohreje, trvalo odpojí.
3. **Obmedzený nabíjací prúd** – R_PROG 3,3 kΩ na TP4056 → 0,36 A (0,7 C), ≈ 0,5 W tepla.
4. **Tlačidlo v batériovej vetve** – s pusteným tlačidlom nie je nič za článkom pod napätím.
5. **Hrubé steny** – najtenšia stena 6,4 mm (nabíjačka), kapsa LiPo 17,1 mm od povrchu.
6. **Izolované vodiče a spoje** – silikónové vodiče, bužírka na každom spoji, kapton pod doskou.
7. **Prevádzkové pravidlá** v [User Guide](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/dokumentacia/pouzivatelska-prirucka): nabíjať s pusteným tlačidlom, pod dohľadom, na nehorľavom podklade; nenechávať na slnku / pri radiátore.
8. **Otvorené:** nehorľavá výstelka kapsy článku a nabíjačky (sľuda / keramický papier, kapsy +0,5–1 mm) – rozhodnúť pred CNC (R12).

**Odhad rizika po opatreniach:** pravdepodobnosť incidentu veľmi nízka (viď [R6](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d1-riadenie/rozhodnutia/rizika/)); dopad obmedzuje odpojenie článku poistkou a hrúbka dreva.

## Elektronika v13 – schéma a breadboard

![Schéma v13](../../img/v13_schematic.png)

![Breadboard v13](../../img/v13_breadboard.png)

## Model v Enterprise Architect

### D4 – System Architecture (ESP32-S3 a micro:bit v2)

Dva varianty architektúry: pôvodný s ESP32-S3 a aktuálny s micro:bit v2.

![D4 – ESP32-S3](../../img/nightjar_7d_d4_architecture_esp32s3.png)

![D4 – micro:bit v2](../../img/nightjar_7d_d4_architecture_microbit.png)

- Spoločné bloky: tlačidlo (napájanie / prebudenie), mikrofón, MCU, zosilňovač, napájanie z dvoch AAA.
- Variant ESP32-S3 má v diagrame aj 40 mm reproduktor pripojený na zosilňovač; variant micro:bit v2 ho nezobrazuje.

Zdroj: balík **7D – Nightjar** v modeli Enterprise Architect, podrobne v [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/).

**Navigation:** [⬆️ Design](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
