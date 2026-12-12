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
guid: "2a3147e9-4586-4ad4-a437-da14c19d0d2b"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "UI Mockups"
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
# 🖥️ UI Mockups

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/03-Design/ui-mockups.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/03-Design/ui-mockups.md)

Nekreslili sme návrhy, rozhrania už existujú. Obrázky sú snímky obrazovky z prehliadača, okrem fotky zámku.

## Fyzická klávesnica

Klávesnica 4x4: cifry 0 až 9, `*` vymaže zadanie, `#` odošle pokus, `A` a `B` prepínajú režim, `C` začne nastavenie nového kódu.

![Zámok zapojený na nepájivom poli](../../img/04-Implementation/breadboard.jpg)

## 3D stránka (`tools/web3d/site`)

Stránka beží v prehliadači bez internetu. Model zámku, klávesnica aj útok sú simulácia podľa nášho firmvéru, časy na doske sú len v sekcii s nameranými hodnotami.

Pracovný stôl s modelom a klávesnicou:

![Pracovný stôl 3D stránky po zadaní 0000](../../img/03-Design/ui-bench.png)

Klávesnica na stránke má rovnaké rozloženie ako skutočná.

![Klávesnica na 3D stránke](../../img/03-Design/ui-keypad.png)

Simulovaný sériový monitor po pokusoch `0000` a `1379`:

![Simulovaný sériový monitor](../../img/03-Design/ui-serial.png)

Útok s nastaveniami šumu a počtu opakovaní. Pod nastaveniami sú štyri grafy, v každom vyskočí stĺpec správnej cifry.

![Simulovaný útok na 3D stránke](../../img/03-Design/ui-attack.png)

Kurz v deviatich kapitolách s úlohami v 3D modeli:

![Kurz na 3D stránke](../../img/03-Design/ui-learn.png)

## Dashboard pre projektor (`tools/show`)

Dashboard má tri karty: Machine reveal, Live keypad a Human vs machine. Na obrázku je Machine reveal po útoku. Dashboard bol pripojený na emulátor, nie na dosku.

![Dashboard tools/show po útoku na emulátor](../../img/03-Design/ui-dashboard.png)
