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
guid: "cc2aa25a-d6c8-4c39-b816-d8d9f60e6e24"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Used Technologies"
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
# 🧰 Used Technologies

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/04-Implementation/used-technologies.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/04-Implementation/used-technologies.md)

| Časť | Technológia | Na čo |
|---|---|---|
| Doska | ESP32 DevKit (ESP32-WROOM-32), jadro ESP32 pre Arduino | firmvér zámku |
| Knižnice firmvéru | Keypad, ESP32Servo | čítanie klávesnice, ovládanie serva |
| Simulácia firmvéru | Wokwi (`wokwi/diagram.json`, odkaz v hlavičke firmvéru) | skúšanie zapojenia bez hardvéru |
| Nástroje na notebooku | Python 3, štandardná knižnica (`argparse`, `csv`, `statistics`, `socket`, `http.server`) | útok, emulátor, dashboard |
| Sériová linka | pyserial 3.5 alebo novší | spojenie s doskou cez USB |
| Grafy | matplotlib 3.5 alebo novší | `plot.py` a `selftest.py` |
| 3D stránka | three.js r147 priamo v repozitári (`tools/web3d/site/vendor`) | 3D model, simulácia a prezentácia v prehliadači |
| 3D model | OpenSCAD, Python s trimesh a numpy | krabička, modely dielov a ich export do GLB (`tools/web3d/build.py`) |
| Diagramy | Enterprise Architect (`docs/uml/HackLock.qea`), Mermaid (`docs/diagrams.md`) | UML model a diagramy na GitHube |
| Dokumentácia kurzu | šablóna kurzu s Docusaurus 3.9 | tieto stránky |

Prečo práve toto. ESP32 je lacná doska s USB a programuje sa v Arduino IDE, ktoré poznáme. Python stačí na meranie času s presnosťou na mikrosekundy (`time.perf_counter`) a pyserial je jediná knižnica, ktorú treba na dosku. three.js je v repozitári priamo, aby 3D stránka fungovala aj bez internetu.
