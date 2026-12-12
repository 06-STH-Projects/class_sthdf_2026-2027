---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.613476+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "ab00c98d-b0df-4361-b5ff-7d5ec9a5ca67"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "code links"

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
# Odkazy na kód

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

| Čo | Súbor | Popis |
|---|---|---|
| Firmvér | [`firmware/hacklock/hacklock.ino`](https://github.com/shot0071/brake-password/blob/main/firmware/hacklock/hacklock.ino) | kontrola PIN v dvoch režimoch (A slabý, B zabezpečený), príkazy `TRY`, `PROBE`, `MODE` |
| Útok a meranie | [`tools/attack/attack.py`](https://github.com/shot0071/brake-password/blob/main/tools/attack/attack.py) | `recover` zistí PIN z času odpovede, `measure` uloží merania |
| Živý výpis a ručné pokusy | [`monitor.py`](https://github.com/shot0071/brake-password/blob/main/tools/attack/monitor.py), [`live.py`](https://github.com/shot0071/brake-password/blob/main/tools/attack/live.py) | čas každej odpovede v termináli |
| Emulátor | [`tools/emulator/emulator.py`](https://github.com/shot0071/brake-password/blob/main/tools/emulator/emulator.py) | zámok v Pythone, dá sa skúšať bez dosky |
| Dashboard na prezentáciu | [`tools/show`](https://github.com/shot0071/brake-password/tree/main/tools/show) | odhalenie PIN, živá klávesnica, človek vs. stroj |
| 3D stránka a prezentácia | [`tools/web3d/site`](https://github.com/shot0071/brake-password/tree/main/tools/web3d/site) | model zámku, simulácia útoku, slajdy |
| Návod na použitie | [`docs/USAGE.md`](https://github.com/shot0071/brake-password/blob/main/docs/USAGE.md) | spustenie nástrojov |
