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
guid: "7eaba872-9baa-4190-a6ce-c8ade661dcfb"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Change Request"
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
# 📮 Change Request

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/09-ChangeManagement/change-request.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/09-ChangeManagement/change-request.md)

| | |
|---|---|
| Zmena | Prepínanie medzi slabým a zabezpečeným režimom za behu, bez nového nahrávania firmvéru |
| Autor | Nazar Bohach |
| Commit | `461b130`, 23. novembra 2026, „Make VULNERABLE mode a runtime switch (no re-flash)“ |

## Stav pred zmenou

Režim sa volil pri preklade. Vo firmvéri bol riadok `#define VULNERABLE 1` alebo `0` a bloky `#if`. Na prepnutie bolo treba zmeniť riadok, firmvér preložiť a nahrať znova. Ukázať na jednej hodine útok aj obranu znamenalo uprostred ukážky nahrávať firmvér.

## Čo sa zmenilo

Podľa správy commitu:

- Vo firmvéri je namiesto `#define` premenná `bool vulnerable`. Obe kontroly, slabá aj zabezpečená s čakaním do 8 ms, sú preložené naraz a vyberá sa medzi nimi za behu.
- Režim sa prepína klávesom `A` (slabý) a `B` (zabezpečený) alebo príkazmi `MODE VULN` a `MODE SAFE`. Doska potvrdí `MODE: VULNERABLE` alebo `MODE: HARDENED`, štartuje v slabom režime a režim vypíše aj po zapnutí.
- `attack.py` dostal pre `recover` aj `measure` parameter `--mode vuln|safe`. Po pripojení pošle príkaz na prepnutie skôr ako prvý pokus, lebo otvorenie sériového portu dosku reštartuje do predvoleného režimu.
- `docs/USAGE.md` opisuje nový prepínač.

Kód, dĺžka PIN, `LEAK_US`, `RESP_US`, riadok `RESULT` a ovládanie výstupov bez čakania zostali rovnaké.
