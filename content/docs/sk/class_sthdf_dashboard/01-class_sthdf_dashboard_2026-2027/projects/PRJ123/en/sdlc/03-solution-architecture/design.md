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
guid: "8646500b-7804-541a-9049-a3a2852a5340"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Diagrams from Enterprise Architect"
sidebar_position: 9

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Blotly — Diagrams from Enterprise Architect"


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Viliam Vachan"

# Zoznam autorov – generuje skript
authors:
  - "Viliam Vachan"
  - "Tomáš Majerník"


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
locale: "en"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-09-17 11:24"

# Dátum poslednej úpravy – dopĺňa človek
modified: "2026-09-17 11:24"

# Stav dokumentu – default "backlog"
status: "done"

# Viditeľnosť – default "public"
privacy: "public"


# ⚖ INTELLECTUAL PROPERTY -------------------------------------------

# Držiteľ práv k obsahu – dopĺňa skript
rights_holder_content: "Viliam Vachan, Tomáš Majerník"

# Systémový vlastník práv
rights_holder_system: "CAA / KNIFE / LetItGrow"

# Licencia
license: "CC-BY-NC-SA-4.0"

# Disclaimer
disclaimer: "Use at your own risk. Methods provided as-is; participation is voluntary and context-aware."

# Copyright
copyright: "© 2026 Viliam Vachan, Tomáš Majerník"


# 🔗 ORIGIN / PROVENANCE ---------------------------------------------

# Repozitár pôvodu
origin_repo: ""

# URL pôvodného repozitára
origin_repo_url: "https://github.com/Vilvac003/PRJ-123-Blotly"

# Commit pôvodu
origin_commit: ""

# Branch pôvodu
origin_branch: ""

# Systém pôvodu (CAA/KNIFE/STHDF…)
origin_system: "CAA"

# Pôvodný autor
origin_author: "Viliam Vachan"

# Importovaný zdroj
origin_imported_from: ""

# Dátum importu
origin_import_date: ""


# 🧱 RESERVED ---------------------------------------------------------

fm_reserved1: ""
fm_reserved2: ""
---

<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

[🏠 Home](../../../../../index.md) · [⬅️ Up](index.md) · [🌐 Slovensky](../../../sdlc/03-solution-architecture/design.md)

# 🧩 Diagrams from Enterprise Architect

All diagrams were made in Enterprise Architect. Each one comes with a sentence about what it shows.

## 1. Business diagram (ArchiMate)

Who needs Blotly and why: stakeholders, drivers, goal, requirements and the business process.

![Business diagram (ArchiMate)](../../img/ea-business.png)

## 2. Business class diagram (UML)

The basic concepts of the system and their relations: user, measurement, paper, cassette and device.

![Business class diagram (UML)](../../img/ea-business-class.png)

## 3. Digital twin (UML)

A virtual copy of the device: 3D model, configuration and measured data.

![Digital twin (UML)](../../img/ea-digital-twin.png)

## 4. Technology diagram (ArchiMate)

The technical parts and how they connect: ESP32-C3, I²C bus, sensor, display, LEDs, button and case.

![Technology diagram (ArchiMate)](../../img/ea-technology.png)

## 5. Architecture – components (UML)

The parts of the firmware and hardware that talk to each other.

![Architecture – components (UML)](../../img/ea-architecture.png)

## 6. Activity diagram (UML)

The measurement procedure step by step, from switching on to the result.

![Activity diagram (UML)](../../img/ea-activity.png)

## 7. Sequence diagram (UML)

Who talks to whom during one measurement: button, firmware, LED, sensor and display.

![Sequence diagram (UML)](../../img/ea-sequence.png)

## 8. State diagram (UML)

Which states the firmware can be in and what switches between them.

![State diagram (UML)](../../img/ea-state.png)

## 9. Use cases (UML)

What the user can do with Blotly.

![Use cases (UML)](../../img/ea-usecase.png)
