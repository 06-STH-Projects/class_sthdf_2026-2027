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
guid: "5ed44af9-ecd5-4d0f-b5b7-154734230021"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Feasibility Study"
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
# 📊 Feasibility Study

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/02-Analysis/feasibility-study.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/02-Analysis/feasibility-study.md)

## Čo sme museli dokázať

Podľa `docs/scope.md` sme mali splniť tri veci. Rozdiel v čase odpovede medzi správnou a nesprávnou cifrou musí byť merateľný a opakovateľný. Nástroj musí nájsť štvorciferný PIN omnoho rýchlejšie ako hrubá sila. A v zabezpečenom režime musí ten istý nástroj zlyhať.

## Riziká a čo sme s nimi spravili

| Riziko (z `docs/scope.md`) | Čo sme spravili |
|---|---|
| Diely kupujeme za vlastné peniaze | Lacné bežné diely: ESP32 DevKit, membránová klávesnica, servo SG90. Rozpočet v README je asi 25 až 30 €. |
| Šum časovania na ESP32 a USB zakryje únik | Metódu sme najprv overili na emulátore (`tools/emulator/emulator.py`). Útok opakuje každý pokus 15-krát a berie medián. Únik sme naschvál zväčšili na 1,5 ms na správnu cifru. |
| Koordinácia tímu | Rozdelené roly: firmvér a bezpečnosť (Nazar), výroba a krabička (Mykola), dokumentácia, diagramy a 3D stránka (Viktor). |

## Čo sme nezvolili

Motorovú závoru. Podľa `docs/scope.md` boli pohyblivé mechanizmy hlavnou príčinou porúch v minulých projektoch, preto veko otvára jedno servo.

Skutočný, nezväčšený únik. Procesor ESP32 beží na 240 MHz, takže bez pauzy by bol rozdiel medzi pokusmi len desiatky nanosekúnd (náš odhad). Odpoveď cez USB pritom trvá asi 2,4 ms a kolíše v desatinách milisekundy. Taký rozdiel by sa na hodine za pár minút nedal ukázať. Preto firmvér v slabom režime po každej správnej cifre čaká `LEAK_US = 1500` µs.

Dva oddelené firmvéry. Na začiatku sa režim volil pri preklade cez `#define VULNERABLE`. Od 23. novembra 2026 je v jednom firmvéri prepínač za behu, viac na stránke [Change Request](../09-Change-Management/change-request.md).

Sieť a mobilnú aplikáciu. Zámok komunikuje len cez USB, aby bol rozsah malý a útok zostal na našom stole.

## Čo ukázali merania

Na skutočnej doske (medián z 20 meraní, `measurements/RESULTS.md`):

| správne cifry na začiatku | slabý režim | zabezpečený režim |
|---:|---:|---:|
| 0 | 2 921 µs | 10 788 µs |
| 1 | 4 066 µs | 10 793 µs |
| 2 | 5 928 µs | 10 377 µs |
| 3 | 7 062 µs | 10 345 µs |

V slabom režime čas rastie po schodoch a útok na doske našiel `1379`. Zabezpečený režim je rovný. Tým je projekt technicky uskutočniteľný. Detaily sú na stránke [Test Results](../07-testing-verification/test-report.md).
