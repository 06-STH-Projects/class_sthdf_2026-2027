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
guid: "10df5b32-315c-40ce-8d3f-bd415fd841bd"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Non-Functional Requirements"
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
# ⚙️ Non-Functional Requirements

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/01-Requirements/non-functional.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/01-Requirements/non-functional.md)

| Požiadavka | Hodnota | Kde sa to overuje |
|---|---|---|
| Cena dielov | asi 25 až 30 € za súpravu | rozpočet v `README.md` (doska, klávesnica, servo, LED, odpory, káble, nepájivé pole, bzučiak) |
| Práca bez internetu | firmvér, útok, emulátor, 3D stránka aj prezentácia bežia bez siete | three.js je priamo v repozitári (`tools/web3d/site/vendor`), dashboard `tools/show` nič nesťahuje |
| Merateľný únik cez USB | rozdiel medzi pokusmi musí byť väčší ako šum sériovej linky | na doske rastie čas o 1,1 až 1,9 ms na každú správnu cifru, `measurements/RESULTS.md` |
| Rovnaký čas v zabezpečenom režime | odpoveď nesmie závisieť od počtu správnych cifier | na doske 10,3 až 10,8 ms pri 0 až 3 správnych cifrách |
| Krabička na tlač | parametrický model, ktorý sa dá upraviť a vytlačiť, našu sme vytlačili | `hardware/enclosure/krabicka_kolega.scad` v OpenSCAD |
| Rozsah útoku | útočíme len na vlastnú dosku s vlastným firmvérom | `docs/scope.md`, poznámka o rozsahu v `README.md` |

Zámok nie je bezpečnostný výrobok. Nemá limit pokusov a klávesy na prepnutie režimu a zmenu kódu môže stlačiť ktokoľvek. Únik je v slabom režime naschvál zväčšený o 1,5 ms na každú správnu cifru, aby sa dal zmerať cez USB.
