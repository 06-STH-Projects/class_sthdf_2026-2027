---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.611981+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "08bd0317-925c-4cbd-bbd5-427359fa6731"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Výsledky testov"
sidebar_position: 22

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Blotly — Výsledky testov"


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
locale: "sk"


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

[🏠 Domov](../../../../index.md) · [⬅️ Nahor](index.md) · [🌐 English](../../en/sdlc/07-testing-verification/test-report.md)

# 📊 Test Results

## Ukážkové meranie (T1, T2)

[![Ukážka merania](../../img/demo-strip.jpg)](../../video/blotly-demo.mp4)

▶ [Video: celý postup merania (22 s)](../../video/blotly-demo.mp4) · [Video: úvodná obrazovka (3 s)](../../video/blotly-start.mp4)

| Veličina | Hodnota v ukážke |
|----------|------------------|
| Referencia čistého papierika | 841 lx |
| Vzorka – dark (LED vypnutá) | 78 |
| Vzorka – lit (LED zapnutá) | 1278 |
| Výsledok (priepustnosť) | **142,7 %** (= 100 × (1278 − 78) / 841) |

Čistý papierik je referencia (100 %). Vyšší výsledok znamená, že papierik prepúšťa viac svetla, teda nasiakol viac mazu.

## Diagnostika chýbajúceho senzora (T3)

Pri odpojenom alebo zle zapojenom BH1750 firmvér vypíše výzvu na kontrolu zapojenia:

![BH1750 not found](../../img/real-bh1750-not-found.jpg)

## Ďalšie testy
Opakovateľnosť (T4), svetlotesnosť skrinky (T5) a rozlíšenie čistých a mastných vlasov (T6) sa vykonajú po osadení do skrinky. Výsledky sa doplnia sem.
