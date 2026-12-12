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
guid: "bb2e507d-c6ee-4c82-ac52-167b1f0e4cdd"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Data Model"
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
# 🗃️ Data Model

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/03-Design/data-model.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/03-Design/data-model.md)

Databázu nemáme. Dáta sú textové riadky na sériovej linke (115200 baud, každý riadok končí znakom nového riadku) a súbory CSV v priečinku `measurements/`. Všetko nižšie je podľa `firmware/hacklock/hacklock.ino` a `tools/attack/attack.py`.

## Správy z notebooku do dosky

| Príkaz | Čo doska spraví | Čo vypíše |
|---|---|---|
| `TRY 1379` | skontroluje PIN, pri správnom otvorí veko servom, pri zlom rozsvieti červenú LED na 200 ms | `OK` alebo `NO`, potom `RESULT OK <µs>` alebo `RESULT NO <µs>` |
| `PROBE 1379` | skontroluje PIN s rovnakým časovaním, ale servom ani LED nepohne | len `RESULT OK <µs>` alebo `RESULT NO <µs>` |
| `MODE VULN` | prepne na slabý režim | `MODE: VULNERABLE` |
| `MODE SAFE` | prepne na zabezpečený režim | `MODE: HARDENED` |
| `RESET` | vráti kód na `1379` | `CODE RESET` |

Iné riadky doska ignoruje a nič neodpovie. Číslo v riadku `RESULT` je čas samotnej kontroly PIN na doske v mikrosekundách, meraný funkciou `micros()`. Nezahŕňa čakanie do 8 ms v zabezpečenom režime ani cestu cez USB.

Po zapnutí doska vypíše `HackLock ready.`, aktuálny režim a dva riadky s nápovedou. Nástroj `attack.py` preto po otvorení portu počká 2 sekundy a vyprázdni vstup.

## Pravidlá PIN

- PIN má presne 4 znaky. Kratší alebo dlhší vstup dostane `NO`, takže `13790` neotvorí.
- Pri vstupe z klávesnice `#` odošle pokus len vtedy, ak sú zadané aspoň 4 znaky. Kratšie zadanie sa ticho zahodí.
- `*` vymaže zadanie a vypíše `cleared`.
- `A` prepne na slabý režim, `B` na zabezpečený.
- `C` začne nastavenie nového kódu: 4 cifry a `#`. Doska vypíše `NEW CODE SET` a samotné cifry nikdy nevypíše. Kratší kód alebo `*` nastavenie zruší (`enrollment cancelled`). Nový kód je len v pamäti RAM a po reštarte platí znova `1379`.
- `D` nemá vlastnú funkciu a zapíše sa ako obyčajný znak.
- Zadané cifry sa na sériovej linke zobrazujú ako `*`.

## Súbory s meraniami

`attack.py measure` zapisuje CSV s týmito stĺpcami:

| Stĺpec | Význam |
|---|---|
| `correct_prefix` | koľko cifier na začiatku pokusu je správnych (0 až 4) |
| `candidate` | odoslaný pokus, napríklad `1300` |
| `answer` | prvý riadok odpovede |
| `elapsed_us` | čas od odoslania po prijatie odpovede na notebooku v mikrosekundách (`time.perf_counter`) |

Ukážka z `measurements/board-vulnerable.csv`:

```text
correct_prefix,candidate,answer,elapsed_us
0,0000,NO,33139.8
0,0000,NO,2923.7
```

Merania na doske vznikli 16. novembra 2026, ešte pred príkazom `PROBE`, preto je v stĺpci `answer` hodnota `NO`. Pri `PROBE` je prvým riadkom odpovede riadok `RESULT`, takže v nových meraniach z dosky bude v stĺpci `answer` celý tento riadok. Emulátor odpovedá na `PROBE` len `OK` alebo `NO`.
