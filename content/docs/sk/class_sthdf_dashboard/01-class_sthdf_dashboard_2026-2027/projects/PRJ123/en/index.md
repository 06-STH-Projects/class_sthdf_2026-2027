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
guid: "884a2ae5-ec74-5c56-82ee-abbf13e5ee8a"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "PRJ123 — Hair oiliness meter"
sidebar_position: 1

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Blotly — PRJ123 — Hair oiliness meter"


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

[🏠 Home](../../../index.md) · [⬅️ Up](../index.md) · [🌐 Slovensky](../index.md)

# PRJ123 — Hair oiliness meter (Blotly)

![Taking a sample with blotting paper at the hair roots](../img/hair-care.jpg)

## Healthy hair starts at the scalp

All hair is different. Some gets greasy by the second day, some lasts a whole week. So many of us wash it every day "just in case", while others wait too long. Your scalp knows best what it needs – we just have no way of finding out.

**Blotly** is a small helper for hair care. With a simple measurement it shows how much sebum ends up on a paper strip from your hair and scalp. The number helps you set your routine: when to wash, which shampoo to try and how changes affect your hair.

- **Know your hair.** A number instead of a guess.
- **Set your routine.** Watch how your hair reacts to a shampoo and to changes in care.
- **Give it exactly what it needs.** No unnecessary washing and no unnecessary waiting.

### Why washing the right way matters

![Washing hair too often or too rarely](img/dve-krajnosti.jpg)

There is no single correct number of washes – all hair needs something different. When you wash rarely, sebum stays on the scalp longer and can irritate it. When you wash more often than needed, it costs time and money, and a harsh shampoo can dry your skin. Blotly gives you a number instead of a guess.

### What Blotly is used for

- **Deciding whether to wash.** Measure in the morning and see from the number whether washing can wait.
- **Finding your routine.** Measure on regular days and see how fast your hair gets oily.
- **Comparing shampoos and care.** After changing shampoo or washing habits, watch whether your hair gets oily more slowly or faster.
- **Noticing scalp changes.** If the numbers change a lot over a longer time, it may be a reason to talk to a specialist.
- **Showing a client the state of their hair.** Hairdressers and salons get an inexpensive aid for consultations.
- **Learning and building.** Makers and students learn how a sensor, a microcontroller and 3D printing work together.

The value on the display is **relative**: it compares the sample strip with a clean strip you measured before. It is not yet calibrated against a professional instrument, so only compare your own measurements with each other.

*Blotly is an educational prototype and does not replace a doctor or a medical device.*

**Blotly — Wash today? Measure, don't guess.**

*Viliam Vachan (ST048), Tomáš Majerník (ST039)*

**In short:** Blotly is a low-cost meter of hair oiliness. A blotting paper soaks up sebum from the hair, an LED shines through it and a light sensor measures how much light got through. More sebum means more light. The display shows the number. **The prototype works** – you can watch it in the video. Anyone can print the case and the sampler on a 3D printer and build the electronics from common parts for about €30. The device comes with a finished mobile web app with history and a chart.

[![Measurement demo](img/demo-strip.jpg)](../video/blotly-demo.mp4)

▶ [Video: the whole measurement (22 s)](../video/blotly-demo.mp4) · [Video: start screen (3 s)](../video/blotly-start.mp4)

- [Presentation / Slides](presentation/slides.md)
- [SDLC](sdlc/index.md)
- [Poster (PDF)](files/blotly-poster.pdf)
