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
guid: "9245d610-a045-4591-84c0-48ab9be23650"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Test Cases"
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
# 🧪 Test Cases

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/05-Testing/test-cases.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/05-Testing/test-cases.md)

Prostredie: D je skutočná doska, E je emulátor, W je 3D stránka v prehliadači.

| ID | Vstup | Režim | Očakávaný výsledok | Čo to overuje | Kde |
|---|---|---|---|---|---|
| TC1 | `1379` a `#` | slabý aj zabezpečený | `OK`, servo otvorí veko na 1,5 s | správny PIN | D, W |
| TC2 | `0000` a `#` | slabý aj zabezpečený | `NO`, červená LED na 200 ms | zlý PIN | D, W |
| TC3 | `137` a `#` | oba | nič sa nestane, pokus sa neodošle | krátke zadanie z klávesnice | W, podľa kódu aj D |
| TC4 | `TRY 13790` | oba | `NO` | kontrola dĺžky, dlhší PIN neotvorí | podľa kódu D a E |
| TC5 | kláves `A` / `B` | | `MODE: VULNERABLE` / `MODE: HARDENED` | prepnutie režimu za behu | W, podľa kódu D |
| TC6 | `C`, `2468`, `#`, potom `2468#` | slabý | `NEW CODE SET`, potom `OK` | nastavenie nového kódu | W |
| TC7 | `PROBE 1379` | slabý | `RESULT OK`, servo sa nepohne | meranie bez pohybu serva | podľa kódu D |
| TC8 | `attack.py recover` | slabý | nájde `1379`, `TRY 1379 -> OK` | útok funguje | D, E |
| TC9 | `attack.py recover` | zabezpečený | nesprávny PIN, `NO` | obrana funguje | E |
| TC10 | `attack.py measure` | slabý | čas rastie s počtom správnych cifier | schody | D, E |
| TC11 | `attack.py measure --secret 1379` | zabezpečený | rovný čas pri 0 až 3 správnych cifrách | rovná čiara | D, E |
| TC12 | `python selftest.py` | oba | všetky kontroly `PASS`, `ALL GOOD` | celý experiment naraz | E |

„Podľa kódu“ znamená, že správanie vyplýva z firmvéru, ale samostatný záznam z dosky v repozitári nemáme.
