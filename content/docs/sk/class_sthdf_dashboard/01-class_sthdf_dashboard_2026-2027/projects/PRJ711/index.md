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
guid: "a96f2a9d-c9f5-4212-b63a-75f10a312579"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "PRJ711 — HackLock"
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

[🏠 Domov](../../index.md) · [⬅️ Nahor](../)
# PRJ711 — HackLock

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

HackLock je vzdelávací kódový zámok s doskou ESP32, klávesnicou 4×4 a servom, ktoré otvára veko. Má jednu chybu, ktorú sme tam dali naschvál: v slabom režime prezradí PIN podľa toho, ako dlho mu trvá odpoveď. V zabezpečenom režime porovná vždy celý PIN a odpovie po pevnom čase, takže rovnaký útok zlyhá. Útočíme len na vlastné zariadenie, je to učebná pomôcka.

## Navigácia

- [Presentation / Slides](./presentation/slides.md) — záverečná prezentácia a ako ju spustiť.
- [SDLC](./sdlc/index.md) — podklady a detailný obsah projektu.

## Projekt v skratke

| | |
|---|---|
| **Označenie** | `PRJ_711_ST003_ST005_ST028` |
| **Tím** | Nazar Bohach (ST003) – firmvér a bezpečnosť · Viktor Hutsuliak (ST005) – dokumentácia, 7Ds, diagramy a 3D prezentácia · Mykola Malesh (ST028) – výroba a krabička |
| **Problém** | Kyberbezpečnosť sa učí najmä z teórie. Časový únik pri porovnaní hesla je neviditeľný a skúšať útoky na cudzích systémoch je nelegálne. |
| **Riešenie** | Zámok, na ktorom útok aj opravu vidno naživo: v slabom režime nájde útok PIN po 40 rôznych pokusoch namiesto 10 000, v zabezpečenom zlyhá. |
| **Stav (december 2026)** | Odprezentované. Na skutočnej doske útok našiel PIN `1379` z času odpovede (601 požiadaviek), zabezpečený režim odpovedá rovno okolo 10,3–10,8 ms. Krabička vytlačená vo FabLabe. |
| **Pre koho** | stredné školy, univerzity, samoukovia a komunity, firemné školenia vývojárov |

## Odkazy

| Čo | Kde |
|---|---|
| Repozitár projektu (firmvér, útok, emulátor, merania) | [github.com/shot0071/brake-password](https://github.com/shot0071/brake-password) |
| Záverečná prezentácia (3D, v prehliadači) | [`tools/web3d/site`](https://github.com/shot0071/brake-password/tree/main/tools/web3d/site), publikovaná vo vetve [`gh-pages`](https://github.com/shot0071/brake-password/tree/gh-pages) |
| Namerané výsledky | [`measurements/RESULTS.md`](https://github.com/shot0071/brake-password/blob/main/measurements/RESULTS.md) |
| Zámer a kritériá úspechu | [`docs/scope.md`](https://github.com/shot0071/brake-password/blob/main/docs/scope.md) |
| Tímová dokumentácia 7Ds | [`PRJ-711-HackLock/projects/7ds`](https://github.com/shot0071/brake-password/tree/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/7ds) |
| Študenti v dashboarde | [ST003](../../students/ST003/index.md) · [ST005](../../students/ST005/index.md) · [ST028](../../students/ST028/index.md) |
