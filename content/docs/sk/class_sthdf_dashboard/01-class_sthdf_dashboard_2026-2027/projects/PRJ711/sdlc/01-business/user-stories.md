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
guid: "8fee4138-0df8-47da-959f-4c7efcc6d8d1"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "User Stories"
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
# 🧑‍🤝‍🧑 User Stories

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/01-Requirements/user-stories.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/01-Requirements/user-stories.md)

| # | Príbeh | Ako vieme, že je splnený |
|---|---|---|
| US1 | Ako študent chcem zadať PIN na klávesnici a vidieť, či zámok otvorí veko, aby som pochopil, čo zámok robí. | `1379` a `#` otvorí veko servom, zlý PIN rozsvieti červenú LED. |
| US2 | Ako študent chcem vidieť, že nesprávny pokus s viac správnymi ciframi trvá dlhšie, aby som pochopil, odkiaľ únik pochádza. | Na doske trvá `0000` asi 2,9 ms a `1000` asi 4,1 ms (medián z 20 meraní). |
| US3 | Ako študent chcem spustiť útok a vidieť, ako nájde PIN cifru po cifre, aby som videl, že útok naozaj funguje. | `attack.py recover` nájde `1379` a overí ho riadkom `TRY 1379 -> OK`. |
| US4 | Ako študent chcem prepnúť zámok do zabezpečeného režimu a zopakovať útok, aby som videl, že oprava pomohla. | Kláves `B` alebo `MODE SAFE`, čas je rovný a útok tipne nesprávny PIN. |
| US5 | Ako učiteľ chcem prepínať režimy a nastaviť nový kód bez nahrávania firmvéru, aby som hodinu nemusel prerušiť. | Klávesy `A`, `B` a `C` fungujú za behu. Nový kód platí do reštartu. |
| US6 | Ako spolužiak, ktorý súpravu stavia znova, chcem mať v repozitári zapojenie, firmvér a postup, aby som ju postavil bez pomoci autorov. | `docs/WIRING.md`, `docs/USAGE.md` a stránka [Setup Instructions](../06-implementation/setup-instructions.md). Či to zvládne niekto mimo tímu, sme zatiaľ neoverili. |
