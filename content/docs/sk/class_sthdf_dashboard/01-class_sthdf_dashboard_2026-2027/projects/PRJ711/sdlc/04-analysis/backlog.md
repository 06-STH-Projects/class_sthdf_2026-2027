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
guid: "4a07ba92-e990-453b-bb39-3102bc293e85"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Improvement Log"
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
# 🔧 Improvement Log

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/07-Maintenance/improvement-log.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/07-Maintenance/improvement-log.md)

| # | Problém alebo nápad | Prečo na tom záleží | Stav |
|---|---|---|---|
| 1 | Firmvér má bzučiak na GPIO 5. To je pin, ktorý ESP32 číta pri štarte (strapping pin). | Pripojený bzučiak môže ovplyvniť štart dosky. Plán v `docs/hacklock-context.md` uvádzal GPIO 22. | otvorené |
| 2 | Firmvér má nepoužité voliteľné výstupy na GPIO 19 a GPIO 5 (bzučiak). Nič na nich nie je zapojené a zelenú LED neplánujeme. | Firmvér tie piny zbytočne prepína. Dajú sa vypnúť nastavením na `-1`, postup je v `docs/WIRING.md`. | otvorené |
| 3 | Zámok nemá limit pokusov. | Hrubá sila funguje aj v zabezpečenom režime: 10 000 PIN po asi 10,8 ms je najviac asi 2 minúty (výpočet z nameraného času). | otvorené |
| 4 | Režim časovania v taktoch procesora a rozpoznanie automatického hádania pomocou strojového učenia nie sú postavené. | Sú v pláne ako rozšírenie. | nehotové |
| 5 | Merania na doske vznikli pred príkazom `PROBE`. | Pri celom PIN sa pohne servo a čas skočí na asi 39 ms. Nové meranie s `PROBE` by tento skok pri skenovaní nemalo. | otvorené |
| 6 | Diagram aktivity útoku v Enterprise Architect píše o orezanom priemere, `attack.py` berie medián. | Model a kód sa nezhodujú. | otvorené |
| 7 | Pri `PROBE` na doske zapíše `attack.py measure` do stĺpca `answer` celý riadok `RESULT`, nie len `OK` alebo `NO`. | Vyplýva to z kódu, kým to niekto neskontroluje na doske. Grafy to neovplyvní. | na overenie |
| 8 | Klávesy `A`, `B` a `C` môže stlačiť ktokoľvek. | Kto stojí pri zámku, zmení režim aj kód. Pre učebnú pomôcku je to v poriadku, pre skutočný zámok nie. | zámerné |

Opravené počas projektu: dlhší PIN ako 4 znaky (`13790`) už neotvorí, lebo firmvér kontroluje dĺžku vstupu. 6. decembra 2026 sme zosúladili dokumentáciu s kódom: `docs/USAGE.md`, `docs/WIRING.md`, `docs/diagrams.md`, `README.md` a `docs/hacklock-context.md` už nespomínajú zelenú LED, voľbu režimu pri preklade ani orezaný priemer a `measurements/RESULTS.md` má poznámku, že merania vznikli pred prepínačom za behu a pred `PROBE`.
