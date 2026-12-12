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
guid: "41e2944c-4593-45da-a2f9-b7338ffcf2cf"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Release Procedure"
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
# 🚀 Release Procedure

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/06-Deployment/release-procedure.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/06-Deployment/release-procedure.md)

## Vetvy

| Vetva | Na čo |
|---|---|
| `main` | firmvér, nástroje a merania. Mení ju tím firmvéru. Z ostatných vetiev do nej nič nepíšeme. |
| `feature/template` | šablóna kurzu, dokumentácia, 3D stránka a prezentácia. Zmeny z `main` sem pravidelne zlučujeme (`git merge origin/main`). |
| `gh-pages` | len obsah `tools/web3d/site`, pre GitHub Pages |

Verzie neoznačujeme tagmi. Verzia je commit, firmvér a nástroje sa menia spolu v jednom commite (príklad je na stránke [Change Request](../09-Change-Management/change-request.md)).

## Zverejnenie 3D stránky

Priečinok `tools/web3d/site` je hotový statický web aj so zostaveným modelom. Z koreňa repozitára, na vetve s 3D stránkou:

```bash
git subtree push --prefix tools/web3d/site origin gh-pages
```

Potom niekto s právami správcu v nastaveniach repozitára (Settings, Pages) zvolí „Deploy from a branch“, vetvu `gh-pages` a priečinok `/ (root)`. Novšiu verziu zverejníme tak, že zmeny commitneme a príkaz spustíme znova.

## Návrat k predošlej verzii

Keď nová verzia 3D stránky nefunguje, vrátime vetvu `gh-pages` na predošlý commit:

```bash
git fetch origin gh-pages
git log --oneline origin/gh-pages
git push --force origin <predošlý-commit>:gh-pages
```

Pri firmvéri stačí nahrať `hacklock.ino` zo staršieho commitu. Kód zámku sa po reštarte aj tak vráti na `1379`.
