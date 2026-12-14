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
guid: "689272f3-687b-548d-ada1-2a04e6a3bda4"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "SDLC"
sidebar_position: 3

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Blotly — SDLC"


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

[🏠 Domov](../../../index.md) · [⬅️ Nahor](../index.md) · [🌐 English](../en/sdlc/index.md)

# 🧭 Project Summary – SDLC v9 (Full Lifecycle)

**V skratke:** Blotly je lacný merač mastnoty vlasov. Zmatňujúci papierik z vlasov nasaje maz, LED ho presvieti a svetelný senzor zmeria, koľko svetla prešlo. Čím viac mazu, tým viac svetla. Číslo ukáže displej. **Prototyp funguje**, môžete si ho pozrieť na videu.

Táto časť je **technická dokumentácia**: požiadavky, analýza, návrh vrátane diagramov z Enterprise Architect, implementácia, testy a nasadenie. Jednoduché vysvetlenie s obrázkami je v [prezentácii](../presentation/slides.md).

| Etapa | Stav |
|---|---|
| 1️⃣ [Business](./01-business/index.md) | ✅ hotové |
| 2️⃣ [Top-level architecture](./02-top-level-architecture/index.md) | ✅ hotové |
| 3️⃣ [Solution architecture](./03-solution-architecture/index.md) | ✅ hotové |
| 4️⃣ [Analysis](./04-analysis/index.md) | ✅ hotové (porovnanie princípov) |
| 5️⃣ [Design](./05-design/index.md) | ✅ hotové |
| 6️⃣ [Implementation](./06-implementation/index.md) | ✅ funkčný prototyp |
| 7️⃣ [Testing & verification](./07-testing-verification/index.md) | ✅ základný funkčný test |
| 8️⃣ [Operation](./08-operation/index.md) | ✅ video, plagát |
| 9️⃣ [Change management](./09-Change-Management/index.md) | ✅ záznam zmien |

[![Ukážka merania](../img/demo-strip.jpg)](../video/blotly-demo.mp4)

▶ [Video: celý postup merania (22 s)](../video/blotly-demo.mp4) · [Video: úvodná obrazovka (3 s)](../video/blotly-start.mp4)
