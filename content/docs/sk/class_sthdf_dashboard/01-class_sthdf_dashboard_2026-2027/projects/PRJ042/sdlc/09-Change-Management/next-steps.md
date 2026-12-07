---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "b388e5bc-ffab-4d76-8124-c1dc10018b7b"
dao: "class_sthdf_dashboard"
title: "next steps"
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

# Ďalšie kroky

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/dalsie-kroky/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/dalsie-kroky/) · [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/navrhy/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/navrhy/)

## Next Steps

### Najbližšie (k 25. 11. 2026)
- [ ] Drevené telo: frézovanie v SmartLabe
- [ ] Povrchová úprava
- [ ] Overenie micro:bitu na fyzickej doske ([KNIFE-021](https://knifes.nightjar.gift/sk/knifes/knife-021/))

### Pôvodný plán pre v13 (do M3, 2. 11. 2026)
- [ ] Objednať diely v13 (techfun.sk, LaskaKit, HESTORE; U3 a C3 u distribútora)
- [ ] Spájkovačka a multimeter
- [ ] Kúpiť hranol KVH Si 60 × 120 (Hornbach), nechať narezať na 333 mm
- [ ] Zmerať ESP32-S3 dosku a výšky dielov, prípadne upraviť `nightjar_v2.py`
- [ ] Breadboard v13: napätia pred článkom, T-01, T-02, T-03, T-07
- [ ] Skompilovať `whistle.ino`, zmerať časy štartu
- [ ] Vybrať nahrávku (3 kandidáti), vystrihnúť 6 s
- [ ] Rozhodnúť o nehorľavej výstelke (CR-02, R12)
- [ ] CAM vo Fusion, rezervovať CNC

### Po semestri
- [ ] CNN detektor (KNIFE-009)
- [ ] Séria vtákov (sova, dudok) s rovnakou doskou
- [ ] KNIFE bezpečnostný checklist Li-ion

## Proposals

### Pre projekt
- CNN na ESP32-S3 namiesto Goertzelovho detektora – odolná voči stálemu tónu ([KNIFE-009](https://knifes.nightjar.gift/sk/knifes/knife-009/)).
- Viac zvukov (volanie „kuik“, tlieskanie krídel) vybraných podľa dĺžky pískania.
- Variant pre náučný chodník: PIR senzor namiesto mikrofónu, väčší článok, v13L na USB pre stále expozície.
- Nehorľavá výstelka kapsy článku (CR-02).

### Pre predmet / komunitu
- Spoločný **bezpečnostný checklist pre Li-ion v drevených/plastových projektoch** ako KNIFE.
- Zdieľaná tabuľka overených CNC posuvov/otáčok a dokončenia pre smrek, lipu, buk, preglejku (podľa stroja v dielni).
- KNIFE „Veľkosť modelu podľa dostupného hranola“ – skript, ktorý škáluje model a kontroluje steny.

**Navigation:** [⬆️ Change Management](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
