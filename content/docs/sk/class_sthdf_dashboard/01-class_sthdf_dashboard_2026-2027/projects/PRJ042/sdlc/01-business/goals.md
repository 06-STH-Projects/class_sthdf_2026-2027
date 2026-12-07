---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "fb451f9f-e22a-4397-bba9-ac63b6670b1a"
dao: "class_sthdf_dashboard"
title: "goals"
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

# Ciele a očakávania

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d1-riadenie/ciele-a-ocakavania/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d1-riadenie/ciele-a-ocakavania/)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

## Hlavný cieľ
Do januára 2027 dodať **funkčného lelka zo smreka**, ktorý zavrčí, keď držíš drevené tlačidlo a zapískaš, nabíja sa cez micro-USB pod chvostom a má dokumentáciu, ktorú zopakuje iný študent.

## SMART ciele
| # | Cieľ | Merateľné | Termín |
|---|---|---|---|
| G1 | Elektronika: pískanie → vrčanie | T-01, T-07 prejdú | 2. 11. 2026 (M3) |
| G2 | Nič pod napätím s pusteným tlačidlom | T-03, hodnota zapísaná | 2. 11. 2026 (M3) |
| G3 | CNC: prvý kus z hranola vyfrézovaný, diely sedia v kapsách | fotky, QA „pred zatvorením“ | 16. 11. 2026 (M4) |
| G4 | Finálny kus namorený a nalakovaný, elektronika vnútri | T-04, T-08 prejdú | 7. 12. 2026 (M6) |
| G5 | Bezpečná konštrukcia (Li-ion v dreve) | chránený článok, F1 77 °C, nabíjanie 0,36 A, steny ≥ 6 mm; výstelka rozhodnutá | pred CNC (M4) |
| G6 | KNIFE publikovaný, web nasadený | odkaz funguje | 14. 12. 2026 (M7) |
| G7 | Rozpočet do 70 € | kusovník s reálnymi cenami | priebežne |

## Očakávania
- **Moje:** naučiť sa CAM a CNC na drevo; dotiahnuť produkt naprieč vrstvami; mať pekný kus na poličke.
- **Vyučujúceho (predpoklad):** vidieť proces (7Ds, evidencia, KNIFE blog), nie len výsledok; KNIFE, ktorý má hodnotu pre ostatných.
- **Dielne a obsluhy CNC:** bezpečná práca, model pripravený podľa ich požiadaviek (prídavky, zaoblenia), dodržané rezervácie.

## Stav cieľov k 15. 10. 2026
| # | Stav | Poznámka |
|---|---|---|
| G1 | 🟡 simulácia a Python model detektora | fyzický breadboard čaká na spájkovačku a multimeter |
| G2 | 🟡 architektúra + simulácia | všetko 0 V do 0,2 ms po pustení (ngspice); nezmerané |
| G3 | 🟡 model v2 hotový | STL polovíc a polotovarov, návod PDF; hranol nekúpený |
| G4 | ⏳ | |
| G5 | 🟡 | F1, ochrana článku, R_PROG v návrhu; výstelka otvorená (CR-02, R12) |
| G6 | 🟢 | KNIFE článok + KNIFE blog 000 až 014, web sa nasadzuje z `main` |
| G7 | 🟢 | elektronika ≈ 35,77 € + U3 a C3, drevo ≈ 6,56 € na vtáka |

**Navigation:** [⬆️ Business](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
