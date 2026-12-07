---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "6abe7a5c-9558-4939-b5f4-c6e92c179bfe"
dao: "class_sthdf_dashboard"
title: "impact analysis"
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
sidebar_position: 3
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Analýza dopadov

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/riadenie-zmien/analyza-dopadov](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/riadenie-zmien/analyza-dopadov)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

| CR | Rozsah | Čas | Náklady | Riziko | Kvalita | Verdikt |
|---|---|---|---|---|---|---|
| CR-01 LiPo nabíjaný v tele | kapsy LiPo, nabíjačky, USB kanál | 0 | +≈ 5 € | ↑ R12 (nabíjanie v dreve) → CR-02 | ↑ pohodlie, bez poklopu | ✅ |
| CR-02 požiarna bezpečnosť | F1, R_PROG, steny; výstelka otvorená | +1 h | +≈ 1 € (+ výstelka ≈ 3–5 €) | ↓↓ R6 / R12 | ↑ dôvera majiteľa | ✅ / ⚠️ výstelka |
| CR-03 mriežka z vnútra | poradie operácií | 0 | 0 | ↓ nulovanie na krivke | ↑ presnosť otvorov | ✅ |
| CR-04 tlačidlo v napájaní | −firmvér spánku | −h | − | ↓ zložitosť | = | ✅ |
| CR-05 lacnejšie diely | + C1, R1 / R2, R_PROG | 0 | −≈ 40 % | ↑ nepostavené | = | ✅ |
| CR-06 pískanie | + ESP32-S3, mikrofón, Q1, U3, C3, R5; firmvér | +≈ 10 h | +≈ 18 € | ↑ falošné spustenie (stály tón 2 kHz), ↑ firmvér neoverený | ↑ interakcia | ✅ |
| CR-07 mikrofón vypnutý | 1 vodič (v13), R6 / R7 (v13L) | +1 h | +0,50 € (v13L) | ↓ vták nepočuje sám seba | ↑ | ✅ |
| CR-08 smrek a kryt v2 | nový model, skript, CAM | +≈ 8 h | drevo ≈ 6,56 € na vtáka | ↑ trhanie vlákien smreka, zubový spoj; ↓ dostupnosť dreva | vták väčší, steny hrubšie | ✅ |
| CR-09 hlavica tlačidla | kanál drieku, hlavica | +1 h | ≈ 0 | ↓ kábel a konektor | ↑ vzhľad | ✅ |
| (hypot.) PIR senzor | iná logika spustenia, otvor | +4 h | +2 € | falošné spustenia v noci | – | ⏸ backlog |
| (hypot.) CNN namiesto Goertzela | model, dáta, firmvér | +20 h | 0 | ↑ čas, ↓ stály tón | ↑ | ⏸ backlog (KNIFE-009) |

## Kritická cesta
CR s dopadom na kapsy (rozmery dielov – najmä ESP32-S3 dosky – a výstelka z CR-02) musia byť uzavreté pred CNC upnutím A (M4, 16. 11. 2026).

**Navigation:** [⬆️ Change Management](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
