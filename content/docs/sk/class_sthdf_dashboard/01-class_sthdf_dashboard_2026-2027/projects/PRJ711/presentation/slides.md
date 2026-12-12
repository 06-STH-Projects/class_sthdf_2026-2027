---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.614705+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "cf96bd52-f929-4e08-9268-e36c17d32947"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "slides"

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

[🏠 Domov](../../../index.md) · [⬅️ Nahor](../)
# PRJ711 — Presentation

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

Prezentácia beží ako 3D stránka v prehliadači, priamo v repozitári: [`tools/web3d/site`](https://github.com/shot0071/brake-password/tree/main/tools/web3d/site), zverejnená aj vo vetve [`gh-pages`](https://github.com/shot0071/brake-password/tree/gh-pages). Má dve cesty: **pitch** (12 slajdov) a **celú verziu** (18 slajdov), prepínajú sa klávesom `P`.

## Spustenie

```bash
git clone https://github.com/shot0071/brake-password.git
cd brake-password
python -m http.server -d tools/web3d/site 8000
```

Potom otvor `http://localhost:8000/#/talk`. Šípky alebo medzerník idú ďalej, `F11` je celá obrazovka. Živé demo na doske ukazuje nástroj [`tools/show`](https://github.com/shot0071/brake-password/tree/main/tools/show).

## Slajdy (celá verzia)

1. HackLock – čo to je a že rovnakú chybu mal Xbox 360 (2007) a Google Keyczar (2009)
2. Pre koho je HackLock – stredné školy, univerzity, samoukovia a komunity, firmy
3. Prečo HackLock – dnes vs. s HackLockom, návrh vyučovacej hodiny (45 min)
4. Ako sa HackLock dostane do tried – otvorený projekt, súprava, workshop
5. Čo vám ukážeme
6. Dva pokusy, dvakrát NIE – 0000 a 1000, rozdiel asi 1 ms (merané na doske)
7. Kde sa PIN kontroluje – klávesnica, doska, čip, pamäť
8. Porovnanie bajt po bajte
9. Oprava – vždy všetky štyri bajty a pevný čas odpovede
10. Stalo sa to aj mimo školy – 2003 až 2024
11. Rovnaká rodina, iné miesto
12. Toto je HackLock – 3D model a skutočná krabička
13. Vyskúšajte si to – správny a nesprávny PIN
14. 40 pokusov namiesto 10 000 – útok v režime A a B
15. Namerané na skutočnej doske
16. Čo náš zámok nezvládne
17. Kto sme a čo ďalej
18. Zdroje – [`docs/talk/SOURCES.md`](https://github.com/shot0071/brake-password/blob/main/docs/talk/SOURCES.md)
