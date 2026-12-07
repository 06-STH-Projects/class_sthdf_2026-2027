---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "9aa7c767-21b5-4e1b-8e05-9de94e3990fd"
dao: "class_sthdf_dashboard"
title: "maintenance"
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

# Údržba

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/udrzba/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/udrzba/)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

> **Stav 2026-10-15 – doska v13, kryt Nightjar v2.** Článok sa nabíja cez micro-USB pod chvostom; nahrávka a firmvér sa menia po rozobratí polovíc. História: [KNIFE blog](https://knifes.nightjar.gift/sk/knifes/).

Údržba lelka je navrhnutá tak, aby bežné úkony (nabíjanie) nevyžadovali rozoberanie a zvyšok sa dal urobiť bez poškodenia – polovice drží len trenie kolíkov.

| Úkon | Interval | Ako | Náradie |
|---|---|---|---|
| Nabitie článku | keď prestane reagovať (odhad ≈ 700 prehraní) alebo raz za 3 mesiace | micro-USB pod chvostom, s pusteným tlačidlom, 1,5–2 h | USB nabíjačka |
| Výmena nahrávky | podľa potreby | rozpáčiť polovice v zárezoch, odpojiť článok, nahrať `/lelek.mp3` cez USB-C prehrávača | PC, USB-C kábel |
| Aktualizácia firmvéru | podľa potreby | rozobrať, nahrať cez USB-C ESP32-S3 s drženým tlačidlom | PC |
| Obnova povrchu dreva | raz za 1–2 roky | jemne P320, vosk (lak podľa potreby) | brúsny papier, vosk |
| Čistenie mriežky a otvoru mikrofónu | podľa potreby | jemný štetec / fúkaním | štetec |
| Kontrola článku | pri každom rozobratí | preliačiny, nafúknutie, zápach → článok vyradiť | – |
| Tepelná poistka F1 | ak prestal fungovať po prehriatí | servis: nový článok + nová poistka | spájkovačka |


## Dlhodobé skladovanie
- Článok skladovať pri ~3,8 V (nie plný, nie prázdny); pri skladovaní nad 3 mesiace odpojiť.
- Drevo mimo priameho slnka a radiátora (smrek pracuje s vlhkosťou).

**Navigation:** [⬆️ Operation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
