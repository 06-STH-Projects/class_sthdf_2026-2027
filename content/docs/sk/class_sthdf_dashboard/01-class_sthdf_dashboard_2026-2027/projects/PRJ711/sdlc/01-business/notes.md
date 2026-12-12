---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.612437+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "2877efa8-a482-4af1-ab2c-ba7c7b80b350"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "notes"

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
# Zámer a kritériá úspechu

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [`docs/scope.md`](https://github.com/shot0071/brake-password/blob/main/docs/scope.md)

**Zámer:** vzdelávací zámok s ESP32 v dvoch variantoch firmvéru – učebnom s časovým únikom a zabezpečenom s porovnaním v konštantnom čase – spolu s emulátorom a nástrojmi na meranie, aby sa dal koncept ukázať, zmerať a opraviť na skutočnom hardvéri.

**Mimo rozsahu:** nie je to skutočný bezpečnostný produkt, neútočíme na cudzie zariadenia, žiadna zložitá mechanika ani sieť.

## Kritériá úspechu (stav december 2026)

| Kritérium | Stav |
|---|---|
| Na učebnom firmvéri je rozdiel v čase odpovede merateľný a opakovateľný | ✅ [`measurements/RESULTS.md`](https://github.com/shot0071/brake-password/blob/main/measurements/RESULTS.md) |
| Nástroj zistí 4-ciferný PIN oveľa rýchlejšie ako hrubá sila | ✅ `1379` po 601 požiadavkách, [`run-recover.log`](https://github.com/shot0071/brake-password/blob/main/measurements/run-recover.log) |
| Na zabezpečenom firmvéri rozdiel nie je merateľný a ten istý nástroj zlyhá | ✅ rovné časy v [`board-hardened.csv`](https://github.com/shot0071/brake-password/blob/main/measurements/board-hardened.csv); útok zlyhal na prezentácii, záznam útoku zatiaľ nie je uložený |
| Človek mimo tímu zostaví súpravu len z repozitára | ⏳ neoverené |
