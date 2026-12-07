---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "2d2f74ea-6ecf-480f-9d2f-73a4af114d2b"
dao: "class_sthdf_dashboard"
title: "test report"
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

# Test report a QA výstupy

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/testovanie/vysledky-testov](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/testovanie/vysledky-testov)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

*(Tabuľka sa dopĺňa po každom testovacom kole. Stav k 15. 10. 2026: hardvér ešte nie je postavený.)*

## Kolo 0 – simulácia a automatické kontroly

| Kontrola | v13 | v13L |
|---|---|---|
| Spoje breadboard = schéma, PCB = schéma | 12 / 12 | 12 / 12 |
| Simulácia, tlačidlo držané, hrá | reproduktor 1,30 V, MICPWR 0 V | + EN 2,97 V |
| Simulácia, tlačidlo držané, počúva | reproduktor 0 V, MICPWR 3,23 V, mikrofón 1,25 V | + EN 2,99 V |
| Simulácia, tlačidlo pustené | všetko 0 V | EN 0,30 V (reset), všetko 0 V |
| Pustenie tlačidla → prehrávač ticho / mikrofón bez napätia / ESP32-S3 vypnutý | 0,08 / 0,06 / 0,20 ms | ≤ 0,17 / 0,17 / 1,6 ms |
| Detektor (Python model): pískanie, tiché pískanie | po 0,26 s | po 0,26 s |
| Detektor: 150 ms cvrlikanie, šum, reč, tlieskanie, vlastné vrčanie | nič | nič |
| Detektor: stály tón 2 kHz | spustí (známe obmedzenie) | spustí (známe obmedzenie) |
| Kryt: najtenšia stena / prekrytie dielov | 6,39 mm / 0 | 6,8 mm / 0 |

## Kolo 1 – breadboard (míľnik M3, plán 2. 11. 2026)

| Test | Namerané | Kritérium | Verdikt |
|---|---|---|---|
| T-01 | – | 6 s | ⏳ |
| T-02 | – s | < 3 s | ⏳ |
| T-03 | – | 0 V | ⏳ |
| T-03b | – mA | ≈ 0,1 / 0,25 A | ⏳ |
| T-07 | – | len 2 kHz | ⏳ |
| T-11 | – V | > 3,3 V | ⏳ |

## Kolo 2 – doska v13 pred zatvorením (M4)

| Test | Namerané | Kritérium | Verdikt |
|---|---|---|---|
| T-01, T-03, T-05, T-07 | – | ako kolo 1 | ⏳ |
| T-10 | – | ∞, F1 OK | ⏳ |

## Kolo 3 – hotový kus (M7, plán 14. 12. 2026)

| Test | Namerané | Kritérium | Verdikt |
|---|---|---|---|
| T-04 | – | OK | ⏳ |
| T-06 | – | OK | ⏳ |
| T-08 | – | 200 | ⏳ |
| T-09 | – | 50/50 | ⏳ |

## Fotky / dôkazy
- multimeter s hodnotami napätí a odberu (fotka) – doplním
- video T-01 a T-07 – doplním

**Navigation:** [⬆️ Testing & Verification](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
