---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "9fb7fdf0-9b47-44d2-b148-39ec6869817a"
dao: "class_sthdf_dashboard"
title: "04 analysis"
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

# 04-Analysis

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

- [Backlog a analýzy – business požiadavky, user stories, nefunkčné požiadavky](./backlog.md)
- [Štúdia uskutočniteľnosti](./feasibility-study.md)
- [Analýza zdrojov, dostupnosti a bezpečnosti](./analysis-notes.md)
- [Riziká](./risks.md)

**Navigation:** [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)

## Funkčné požiadavky

- Zariadenie musí rozpoznať ľudské pískanie, kým používateľ drží tlačidlo.
- Po rozpoznaní pískania musí prehrať odpoveď vtáka a potom znova počúvať.
- Po pustení tlačidla sa musí vrátiť do nečinnosti.
- Rozpoznávanie musí bežať priamo v zariadení, bez pripojenia na internet.
- Firmvér sa musí dať nahrať cez USB bez špeciálneho programátora.

## Nefunkčné požiadavky

- **Spoľahlivosť:** reč, tlieskanie, hudba ani vlastná odpoveď vtáka nesmú spustiť falošné rozpoznanie.
- **Odozva:** odpoveď do 3 s od pískania.
- **Pamäť:** model a medzivýsledky sa musia zmestiť do 128 kB RAM micro:bitu V2.
- **Pokojový stav:** s pusteným tlačidlom zariadenie neodoberá.
- **Bezpečnosť:** v drevenom tele žiadna jednotlivá chyba nesmie viesť k požiaru (vrstvy ochrany).
- **Cena:** výrobný náklad v sérii ≈ 20 € na kus.
- **Licencie:** nahrávky vtákov s licenciou CC a uvedeným autorom.

## Používateľské roly

- **Majiteľ vtáka** – drží tlačidlo, píska, počúva; nabíja alebo mení batérie.
- **Kupujúci darčeka** – vyberá edíciu (plast / drevo).
- **Tvorca / servis** – nahráva firmvér, mení model alebo nahrávku.

![D2 – Stakeholder Map (Enterprise Architect)](../../img/nightjar_7d_d2_stakeholders.png)

## Kľúčové otázky a odpovede

| Otázka | Odpoveď |
|---|---|
| Dá sa pískanie rozpoznať bez ďalšieho čipu? | Áno. Najprv Goertzelove filtre na ESP32-S3, nakoniec DS-CNN na log-Mel príznakoch. |
| Zmestí sa neurónová sieť do micro:bitu V2? | Áno. DS-CNN V4: 46,9 k parametrov, ~54 KiB INT8, ~38 KiB špičkové aktivácie. |
| Ako zabrániť optimistickému odhadu presnosti? | Rozdelenie datasetu nezávislé od interpreta (25 / 5 / 7 osôb). |
| Aké drevo a aká veľkosť? | Veľkosť vtáka určuje hranol, ktorý sa dá kúpiť: smrekový KVH 60 × 120 mm → 313 × 113 × 100 mm. |
| Vlastná doska alebo hotová? | Vlastná doska (v1 – v16) bola odložená; hotový micro:bit V2 je logisticky lacnejší a spoľahlivejší. |

## Dataset a model

| Množina | Vzorky | Interpreti | Hum | Whistle |
|---|---:|---:|---:|---:|
| Trénovacia | 711 | 25 | 521 | 190 |
| Validačná | 144 | 5 | 106 | 38 |
| Testovacia | 209 | 7 | 153 | 56 |
| **Spolu** | **1 064** | **37** | **780** | **284** |

Dataset: podmnožina **MLEnd Hums & Whistles**. Podrobnosti reťazca sú v
[06-Implementation → rozpoznávanie pískania](../06-implementation/whistle-detection.md).

## Bezpečnostná analýza (drevená edícia s Li-ion článkom)

| Príčina | Následok | Bariéry |
|---|---|---|
| skrat na vodičoch / doske | veľký prúd, prehriatie | ochranný obvod článku; izolované vodiče; tlačidlo v batériovej vetve |
| hlboké vybitie | riziko pri ďalšom nabíjaní | ochranný obvod článku; TP4056 s ochranou |
| prehriatie článku | tepelný únik | tepelná poistka; steny ≥ 6,4 mm |
| nabíjanie veľkým prúdom | prehriatie v dreve | R_PROG 3,3 kΩ → 0,36 A; nabíjanie pod dohľadom |

Variant s micro:bitom napájaný z batérií AAA toto riziko odstraňuje.

## Riziká

Najvyššie skóre majú vytrhnuté vlákna smreka pri frézovaní, oneskorené alebo vypredané diely, falošné
spustenie detektora a časová tieseň. Úplný register je v [Riziká](./risks.md).
