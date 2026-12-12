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
guid: "91364c9f-77b9-4343-a2a5-a635d9b7b90a"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Project Summary – SDLC v9 (Full Lifecycle)"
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

[🏠 Domov](../../../index.md) · [⬅️ Nahor](../)
# 🧭 Project Summary – SDLC v9 (Full Lifecycle)

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/index.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/index.md)

HackLock je kódový zámok s doskou ESP32, klávesnicou 4x4 a servom, ktoré otvára veko. Má dva režimy. V slabom režime kontrola PIN skončí pri prvej nesprávnej cifre, takže čas odpovede prezradí, koľko cifier sedí. V zabezpečenom režime porovná vždy celý PIN a odpovie po pevnom čase. Notebook meria čas odpovede cez USB a v slabom režime z neho zistí PIN. Útočíme len na vlastné zariadenie, je to učebná pomôcka.

Fázy nižšie opisujú, ako sme projekt robili: čo sme chceli dosiahnuť, čo sme museli overiť, ako je zámok navrhnutý a postavený, ako sme ho testovali, ako sa spúšťa a zverejňuje, čo ešte chýba a ako sme riadili zmeny. Všetky čísla pochádzajú z repozitára, hlavne z `measurements/` a z firmvéru.

## 📂 Etapy SDLC

1️⃣ [**Requirements**](01-business/index.md) – Zachytenie potrieb, cieľov a očakávaní používateľov.
2️⃣ [**Analysis**](04-analysis/index.md) – Analýza uskutočniteľnosti, rizík a alternatív riešenia.
3️⃣ [**Design**](03-solution-architecture/index.md) – Návrh architektúry, dátového modelu a UI/UX.
4️⃣ [**Implementation**](06-implementation/index.md) – Realizácia návrhu – kód, konfigurácia, build pipeline.
5️⃣ [**Testing**](07-testing-verification/index.md) – Overenie kvality – test cases, QA checklist, výsledky.
6️⃣ [**Deployment**](08-operation/index.md) – Nasadenie riešenia, demo alebo prezentácia MVP.
7️⃣ [**Maintenance**](08-operation/maintenance.md) – Údržba a drobné vylepšenia po nasadení.
8️⃣ [**Documentation**](08-operation/operations.md) – Používateľská a technická dokumentácia.
9️⃣ [**Change Management**](09-Change-Management/index.md) – Riadenie zmien – Change Log, Impact Analysis, CR.
