---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.391822+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "7ae2c68d-df4b-40ed-b29f-cbb4fc7af26c"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "project outcomes"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "ST017 Ondrej Špánik – projekt PRJ042 Nightjar"


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Ondrej Špánik"

# Zoznam autorov – generuje skript
authors:
  - "Ondrej Špánik"
  - "Aymeric Portal"


# 🗂 CLASSIFICATION ---------------------------------------------------

# Nadradená kategória – môže doplniť používateľ
category: ""

# Typ dokumentu (guide, case, tutorial...) – používateľ (voliteľné)
type: ""

# Priorita (low/medium/high) – voliteľné
priority: ""

# Tagy – odporúča sa 2–6 tagov.
# Typy tagov:
#   - rámce: knife, 7ds, sdlc, q12
#   - účel: tutorial, guide, pattern, case-study
#   - téma: git, backup, ai, communication
#   - úroveň: beginner, intermediate, advanced
tags: []


# 🌍 LOCALIZATION -----------------------------------------------------

# Jazyk dokumentu – doplní skript podľa štruktúry
locale: "sk"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-09-17 11:24"

# Dátum poslednej úpravy – dopĺňa človek
modified: "2026-12-07 14:45"

# Stav dokumentu – default "backlog"
status: "published"

# Viditeľnosť – default "public"
privacy: "public"


# ⚖ INTELLECTUAL PROPERTY -------------------------------------------

# Držiteľ práv k obsahu – dopĺňa skript
rights_holder_content: "Roman Kazicka"

# Systémový vlastník práv
rights_holder_system: "CAA / KNIFE / LetItGrow"

# Licencia
license: "CC-BY-NC-SA-4.0"

# Disclaimer
disclaimer: "Use at your own risk. Methods provided as-is; participation is voluntary and context-aware."

# Copyright
copyright: "© 2025 Roman Kazicka"


# 🔗 ORIGIN / PROVENANCE ---------------------------------------------

# Repozitár pôvodu
origin_repo: ""

# URL pôvodného repozitára
origin_repo_url: ""

# Commit pôvodu
origin_commit: ""

# Branch pôvodu
origin_branch: ""

# Systém pôvodu (CAA/KNIFE/STHDF…)
origin_system: "CAA"

# Pôvodný autor
origin_author: "Roman Kazicka"

# Importovaný zdroj
origin_imported_from: ""

# Dátum importu
origin_import_date: ""


# 🧱 RESERVED ---------------------------------------------------------

fm_reserved1: ""
fm_reserved2: ""
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

[🏠 Domov](../../../index.md) · [⬅️ Nahor](../)
# 📦 ST017 — Project Outcomes

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/vystupy-projektu/](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/vystupy-projektu/).

## 🔖 Stav projektu
*(Stránka sa priebežne aktualizuje – posledná úprava 25. 11. 2026.)*

| Oblasť | Stav | Poznámka |
|---|---|---|
| Návrh krytu (3D model) | 🟢 3D vytlačený | 1,2× skutočná veľkosť, otvor na USB nabíjanie + dáta, kolík tlačidla napájania, otvory na reproduktor a mikrofón; CNC model z [KNIFE-014](https://knifes.nightjar.gift/sk/knifes/knife-014/) |
| Drevo | 🟢 vlastné drevo | smrekový KVH 60 × 120 mm, OBI / Hornbach |
| Elektronika | 🟢 micro:bit V2 | nahrádza breadboard s ESP32-S3 ([KNIFE-018](https://knifes.nightjar.gift/sk/knifes/knife-018/)): logisticky lacnejší, mikrofón a reproduktor na doske ([KNIFE-019](https://knifes.nightjar.gift/sk/knifes/knife-019/)) |
| Firmvér | 🟢 živé demo | rozpoznávanie pískania na micro:bite V2 ([KNIFE-020](https://knifes.nightjar.gift/sk/knifes/knife-020/), [KNIFE-021](https://knifes.nightjar.gift/sk/knifes/knife-021/)) |
| CNC výroba | 🟡 prebieha | frézujú zamestnanci SmartLabu |
| Dokončenie | ⚪ neprebehlo | povrch na záverečnom slajde: lazúra Slovlux s ľanovým olejom a voskom, orech |
| Dokumentácia | 🟢 funguje | tento web, KNIFE blog (KNIFE-000 až 021), [prezentácia](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/pitch-prezentacia/) |

- **Čo funguje:** rozpoznávanie pískania na micro:bite V2 a 3D vytlačený lelek (oboje v živom deme), dokumentačný pipeline (Docusaurus + Vercel).
- **Čo nie:** drevený lelek – frézovanie prebieha v SmartLabe.

![Lelek – model krytu v2](../img/side_left.png)

## 🧩 Výstupy podľa SDLC / V-modelu

![V-model projektu](../img/v-model.svg)

1. **Business požiadavky** – [SDLC 01 Requirements](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/poziadavky/): drevený lelek, ktorý na tlačidlo + pískanie zavrčí; v pokoji nič neodoberá; nabíja sa bez rozoberania.
2. **Top Level Architecture** – [Architecture Diagram](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/navrh/diagram-architektury): tlačidlo v napájaní → ESP32-S3 + MAX9814 → Q1 → DFPlayer Pro → R1 ∥ R2 → reproduktor; LiPo 500 mAh + TP4056 + F1 (v13).
3. **Solution Architecture** – dve polovice z hranola, kapsy pre dosku, ESP32-S3, LiPo, nabíjačku, reproduktor a mikrofón; USB kanál pod chvostom; hlavica tlačidla na švíku.
4. **Analysis** – [Feasibility Study](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/analyza/studia-realizovatelnosti): výber dreva podľa dostupných hranolov, prúdová bilancia, výber batérie.
5. **Design** – [SDLC 03 Design](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/navrh/): rozmery, kapsy, mriežka, schéma v13 / v13L.
6. **Implementation** – [SDLC 04 Implementation](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/implementacia/): CAM, postup výroby, kusovník v13.
7. **Verification & Testing** – [SDLC 05 Testing](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/testovanie/): pískanie, zvuk, nabíjanie, rozobratie, mechanika.
8. **Operation** – [User Guide](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/dokumentacia/pouzivatelska-prirucka): používanie, nabíjanie micro-USB, výmena nahrávky.

## 🏆 Finálny produkt
- **Čo reálne dodám:** finálny lelek zo smreka + drevená hlavica tlačidla + tento web + KNIFE + repozitár s modelom, CAM, doskami a firmvérom.
- **Ako to vyzerá zatiaľ:** model a dielňa (fotky z výroby doplním priebežne):

| | |
|---|---|
| ![Model – pravý bok, vrch a spodok](../img/bird_v2_colored_sides_top_base.jpg) | ![Model – vnútro pravej polovice s dielmi](../img/bird_v2_colored_inside_right_half.jpg) |
| ![CNC fréza v dielni](../img/cnc_machine.jpg) | ![CNC frézy – detail](../img/cnc_router_bits_closeup.jpg) |

- **Repo:** [github.com/iairu/PRJ-042-Documentation](https://github.com/iairu/PRJ-042-Documentation)
- **Demo video:** *(doplním po M6 – odkaz na YouTube / repozitár)*
- **Web:** táto dokumentácia (Vercel)

## 🧭 Porovnanie s Project Summary

| Plánované (Project Summary) | Skutočnosť | Komentár |
|---|---|---|
| Finálny kus do 7. 12. 2026 | model v2 hotový 14. 10. | drevo: smrek namiesto buka (dostupnosť) |
| V pokoji nič pod napätím | v13: tlačidlo v batériovej vetve; po pustení všetko vypnuté do 0,2 ms (simulácia) | zmerať na postavenom kuse |
| Zvuk do 3 s po pískaní, počuteľný na 5 m | odhad ≈ 1,8 s od stlačenia | test T-01 |
| Nabíjanie bez rozoberania | micro-USB pod chvostom, 0,36 A | test |
| Bezpečnostný checklist pred vložením článku | F1, ochrana článku, steny ≥ 6,4 mm v návrhu; výstelka otvorená | fáza E |
| KNIFE publikovaný | KNIFE článok + KNIFE blog 000–014 | |

## 🔌 Súčiastky v13 (batéria)

*Interaktívne karty súčiastok sú v pôvodnej dokumentácii: [knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/vystupy-projektu/](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/vystupy-projektu/).*

## 🔌 Súčiastky v13L (napájanie z USB)

*Interaktívne karty súčiastok sú v pôvodnej dokumentácii: [knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/vystupy-projektu/](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/vystupy-projektu/).*

Celý vývoj dosky (v1 až v13), opravy a ceny jednotlivých verzií sú v [KNIFE blogu](https://knifes.nightjar.gift/sk/knifes/).

## Vyplnená šablóna 7Ds v Enterprise Architect

Export z balíka **PRJ-042 / NightJar** v triednom modeli Enterprise Architect (úplná šablóna 7Ds, D1–D7), vyplnený podľa dokumentácie projektu v decembri 2026. Všetky diagramy: [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/). Diagramy sú rozdelené podľa SDLC na stránkach projektu [PRJ042](../../../projects/PRJ042/index.md).

![Prehľad – zhrnutie projektu a odkazy na D1–D7](../../../projects/PRJ042/img/ea/nightjar_ea_00_overview.png)

*Prehľad – zhrnutie projektu a odkazy na D1–D7*

---

## Navigácia
- [↩️ Späť](../index.md)
