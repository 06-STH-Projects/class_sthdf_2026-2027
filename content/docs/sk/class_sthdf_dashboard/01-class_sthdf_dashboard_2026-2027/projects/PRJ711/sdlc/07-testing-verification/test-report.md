---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.610935+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "032e2425-016e-43ab-8dff-b24835bd8747"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Test Results"
sidebar_position: 711

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "PRJ711 HackLock – vzdelávací kódový zámok s ESP32, ktorý prezradí PIN cez čas odpovede"


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Viktor Hutsuliak"

# Zoznam autorov – generuje skript
authors:
  - "Viktor Hutsuliak"
  - "Nazar Bohach"
  - "Mykola Malesh"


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
modified: "2026-12-12 16:00"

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
origin_repo: "shot0071/brake-password"

# URL pôvodného repozitára
origin_repo_url: "https://github.com/shot0071/brake-password"

# Commit pôvodu
origin_commit: ""

# Branch pôvodu
origin_branch: "main"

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

[🏠 Domov](../../../../index.md) · [⬅️ Nahor](../)
# 📊 Test Results

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/05-Testing/test-results.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/05-Testing/test-results.md)

## Meranie na skutočnej doske

Merania sú z 16. novembra 2026. Vtedajší firmvér volil režim pri preklade (`VULNERABLE 1` pre slabý a `VULNERABLE 0` pre zabezpečený) a príkaz `PROBE` ešte neexistoval, nástroj posielal `TRY`. Každý pokus sme zmerali 20-krát a v tabuľke je medián (namerané, `measurements/RESULTS.md`).

| správne cifry na začiatku | slabý režim (µs) | zabezpečený režim (µs) |
|---:|---:|---:|
| 0 | 2 921 | 10 788 |
| 1 | 4 066 | 10 793 |
| 2 | 5 928 | 10 377 |
| 3 | 7 062 | 10 345 |
| 4 (celý PIN) | 39 189 | 38 888 |

V slabom režime čas rastie po schodoch o 1,1 až 1,9 ms na každú správnu cifru. Zabezpečený režim je pri 0 až 3 správnych cifrách rovný okolo 10,4 ms: 8 ms pevnej odpovede a asi 2,4 ms cesta cez USB. Pri celom PIN skočia oba režimy na asi 39 ms. Pravdepodobne je to následok otvorenia zámku (servo a LED), nie porovnávania PIN.

![Čas odozvy podľa počtu správnych cifier](../../img/05-Testing/board-leak.png)

Útok na slabý režim na doske našiel `1379` (`measurements/run-recover.log`). Správna cifra bola pred druhou najlepšou o 1,15 ms, 1,86 ms a 1,38 ms na pozíciách 1 až 3. Na štvrtej pozícii bol rozdiel 31 ms, lebo správny PIN pohol servom. Útok na zabezpečený režim na doske zaznamenaný nemáme.

## Emulátor

`python selftest.py` spustí emulátor v oboch režimoch, útok a meranie s 25 opakovaniami. Výsledok z nášho behu 6. decembra 2026 (namerané na notebooku, bez USB):

| správne cifry na začiatku | slabý režim (µs) | zabezpečený režim (µs) |
|---:|---:|---:|
| 0 | 121 | 8 146 |
| 1 | 1 679 | 8 226 |
| 2 | 3 196 | 8 210 |
| 3 | 4 700 | 8 217 |
| 4 | 6 131 | 8 216 |

V slabom režime útok našiel `1379`. V zabezpečenom tipol `0311` a dostal `NO`. Všetky kontroly skončili `PASS` a výpis riadkom `ALL GOOD - the experiment is crisp.`

![Emulátor: schody po 1,5 ms a rovná čiara okolo 8,2 ms](../../img/05-Testing/emulator-leak.png)

## 3D stránka

Útok na 3D stránke je simulácia, časy nie sú merané. Model je v `tools/web3d/site/js/timing.js`: základ 2900 µs (zaokrúhlené z nameraných 2921 µs), 1500 µs za každú správnu cifru a náhodný šum. V slabom režime nájde `1379` po 600 požiadavkách, v zabezpečenom zlyhá.
