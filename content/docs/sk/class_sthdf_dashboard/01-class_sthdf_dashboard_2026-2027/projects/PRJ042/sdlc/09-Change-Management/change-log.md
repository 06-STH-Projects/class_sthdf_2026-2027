---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "543ef08f-8bc7-4db1-93da-b230287c0250"
dao: "class_sthdf_dashboard"
title: "change log"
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

# Change log

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/riadenie-zmien/zaznam-zmien](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/riadenie-zmien/zaznam-zmien)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

| Dátum | Verzia | Popis | Dôvod |
|---|---|---|---|
| 2026-09-21 | docs-0.1 | Založenie dokumentácie projektu LELEK: deliverables, 7Ds, SDLC, Q12, KNIFE, ilustrácie | štart projektu |
| 2026-09-27 | hw-v1 → v4 | Doska zmenšená a pretvarovaná na pás 89,4 × 27,9 mm do brucha vtáka; nabíjateľný LiPo + TP4056 (CR-01) | tvar vtáka, zásoby obchodov ([KNIFE-003](https://knifes.nightjar.gift/sk/knifes/knife-003/)) |
| 2026-09-28 | hw-v5 | Diely z TME, SPICE modely, breadboard pohľad | nedostupné diely ([KNIFE-002](https://knifes.nightjar.gift/sk/knifes/knife-002/)) |
| 2026-10-01 | hw-v6 | Tlačidlo v napájacej vetve – nula v pokoji bez firmvéru, 4 súčiastky (CR-04) | jednoduchosť ([KNIFE-004](https://knifes.nightjar.gift/sk/knifes/knife-004/)) |
| 2026-10-03 | hw-v7 | techfun.sk + LaskaKit, C1 470 µF, R1 ∥ R2 = 5 Ω, R_PROG 3,3 kΩ (CR-05) | cena bez straty kvality ([KNIFE-005](https://knifes.nightjar.gift/sk/knifes/knife-005/)) |
| 2026-10-05 | hw-v8 | Tepelná poistka F1 77 °C (CR-02) | Li-ion v dreve |
| 2026-10-12 | hw-v9 / v10 | ESP32-S3 + mikrofón MAX9814 + Q1: hrá len pri tlačidle **a** pískaní (CR-06) | interakcia ([KNIFE-008](https://knifes.nightjar.gift/sk/knifes/knife-008/)) |
| 2026-10-12 | hw-v11 / v12 | Len nevyhnutné súčiastky; rozloženie na 60-stĺpcovom breadboarde | [KNIFE-010](https://knifes.nightjar.gift/sk/knifes/knife-010/), [KNIFE-011](https://knifes.nightjar.gift/sk/knifes/knife-011/) |
| 2026-10-12 | hw-v13 / v13L | Mikrofón z GPIO6, vypnutý počas hrania; v13L: tlačidlo drží ESP32-S3 v resete (CR-07) | [KNIFE-013](https://knifes.nightjar.gift/sk/knifes/knife-013/) |
| 2026-10-14 | kryt v2 | Smrekový hranol 60 × 120, vták 313 × 113 × 100 mm, kolíky, R4 rohy, hlavica tlačidla na švíku (CR-08, CR-09) | konzultácia s obsluhou CNC ([KNIFE-014](https://knifes.nightjar.gift/sk/knifes/knife-014/)) |
| 2026-10-15 | hw-v14 / v14L | Súčiastky objednateľné na Slovensku / v Česku: modul LDO LaskaKit XC6220 namiesto MCP1700 + C3, poistka Hadex K368 84 °C namiesto 77 °C Proffuse, MAX9814 z LaskaKitu | dostupnosť ([KNIFE-015](https://knifes.nightjar.gift/sk/knifes/knife-015/)) |
| 2026-10-15 | hw-v15FULL | v14 + v14L v jednej doske: D1 1N5819, Q2 NDP6020P (plôšky na vodiče), R8 470R, J1 + IN+, F1 za oboma zdrojmi | nabíjanie s pripojeným článkom; posudok v14 ([KNIFE-016](https://knifes.nightjar.gift/sk/knifes/knife-016/)) |
| 2026-10-16 | hw-v16FULL | XIAO ESP32-S3 (U1), MAX98357A (U2), INMP441 (J3), R3 10k; tlačidlo budí ESP32-S3 z hlbokého spánku a zapína zosilňovač; DFPlayer Pro, TP4056, D1, Q1, Q2, R5, R8, XC6220, MAX9814 a vývojová doska odstránené | prehľad dosiek a rýchly štart ([KNIFE-017](https://knifes.nightjar.gift/sk/knifes/knife-017/)) |
| 2026-11-07 | hw-v18 | XIAO ESP32-S3 (U1), MAX98357A (U2), INMP441 (J3), R3 10k na breadboarde; tlačidlo budí ESP32-S3 z hlbokého spánku a zapína zosilňovač, prvé hotové bežie z milisekúnd | 3D vytlačenie nightjara, CNC po montáži komponentov ([KNIFE-018](https://knifes.nightjar.gift/sk/knifes/knife-018/)) |
| 2026-11-25 | hw-microbit / 3D tlač | micro:bit V2 namiesto XIAO ESP32-S3 + MAX98357A + INMP441; telo v 1,2× skutočnej veľkosti s otvorom na USB, kolíkom tlačidla napájania, otvormi na reproduktor a mikrofón; frézuje SmartLab | cena logistiky ([KNIFE-019](https://knifes.nightjar.gift/sk/knifes/knife-019/), [KNIFE-020](https://knifes.nightjar.gift/sk/knifes/knife-020/), [KNIFE-021](https://knifes.nightjar.gift/sk/knifes/knife-021/)) |
| 2026-10-15 | docs-0.3 | KNIFE blog (príspevok na KNIFE), karty súčiastok, všetky stránky aktualizované na v13 a kryt v2 | prehľadnosť |

**Navigation:** [⬆️ Change Management](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
