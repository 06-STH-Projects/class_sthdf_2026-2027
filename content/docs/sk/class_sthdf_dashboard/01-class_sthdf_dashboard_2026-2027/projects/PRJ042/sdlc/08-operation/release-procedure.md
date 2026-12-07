---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "ef9da5d3-4c3c-4d45-ace5-6327adac6bb7"
dao: "class_sthdf_dashboard"
title: "release procedure"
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
sidebar_position: 4
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Postup vydania

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/nasadenie/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/nasadenie/) · [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/nasadenie/postup-vydania](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/nasadenie/postup-vydania)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

## 06 Deployment

> **Stav 2026-10-15 – doska v13, kryt Nightjar v2.** DEV (breadboard) čaká na spájkovačku a multimeter; docs sa nasadzujú z `main`. História: [KNIFE blog](https://knifes.nightjar.gift/sk/knifes/).

„Nasadenie“ hardvérového projektu = **finálna montáž, demo a odovzdanie** hotového lelka + publikovanie dokumentácie.


### Prostredia
| Prostredie | Čo to je | Stav |
|---|---|---|
| DEV | breadboard v13 + laboratórny zdroj | plán M3 |
| STAGE | doska v13 + prvá vyfrézovaná polovica (skúška káps) | plán M4 |
| PROD | finálny smrekový kus, namorený a nalakovaný | plán M6 |
| DOCS | tento web na Verceli (`make build`) | ✅ beží |

## 🚀 Release Procedure

### Verzovanie
- **Firmvér:** `fw-vX.Y` v hlavičke `whistle.ino` + git tag; `LELEK_BOARD` musí zodpovedať postavenej doske (13).
- **Doska:** `LELEK_board_vN` (.fzz, `docs/vN_parts.md`, obrázky; Gerbery pred objednávkou).
- **Kryt:** `nightjar_v2` (STL v `stl_v2/`, `report_v2.json`, `NIGHTJAR_V2_GUIDE.pdf`); zmena hranola alebo dielov = nový beh `nightjar_v2.py`.
- **Dokumentácia:** release tag v pätičke webu (Makefile `RELEASE_TAG`).

### Kroky release finálneho kusu
1. QA checklist „pred odovzdaním“ splnený ([QA](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/testovanie/kontrolny-zoznam-qa)).
2. Firmvér `fw-v1.0` nahratý; tag v gite: `git tag fw-v1.0 && git push --tags`.
3. Testy T-01 … T-11 zapísané v [Test Results](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/testovanie/vysledky-testov).
4. Fotky z výroby a video, odkazy v [Demo Links](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/nasadenie/demo-odkazy).
5. Dokumentácia: `make build` prejde bez chýb; push do `main` → Vercel nasadí.
6. Fyzické odovzdanie: nabitý lelek + micro-USB kábel + vytlačený [User Guide](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/dokumentacia/pouzivatelska-prirucka).

### Rollback plán
- **Firmvér:** polovice sa dajú rozobrať (kolíky lepené len v jednej) – firmvér sa nahrá cez USB-C ESP32-S3 aj po dokončení.
- **Nahrávka:** cez USB-C prehrávača po rozobratí, bez článku.
- **Kryt:** nový kus z ďalšieho polotovaru (z 2,5 m hranola sú 3 vtáky + rezervná polovica).
- **Dokumentácia:** `git revert` + redeploy.

**Navigation:** [⬆️ Operation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
