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
guid: "16d9933d-412f-472c-958c-c775a824a8aa"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "QA Checklist"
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
# ✅ QA Checklist

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/05-Testing/qa-checklist.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/05-Testing/qa-checklist.md)

Body 0 až 9 sú z plánu projektu (`docs/hacklock-context.md`, časť 5), kritériá úspechu z `docs/scope.md`. Stav je podľa toho, čo je v repozitári.

## Plán zámku

| # | Bod | Stav | Dôkaz alebo čo chýba |
|---|---|---|---|
| 0 | Blink na ESP32 | bez záznamu | v repozitári nie je |
| 1 | Klávesnica vypíše všetkých 16 kláves | hotové | test `sketch_nov08a`, rozloženie prepísané vo firmvéri |
| 2 | Výstupy fungujú | čiastočne | servo a červená LED áno, bzučiak nie je zapojený |
| 3 | Logika zámku | hotové | `1379` otvorí, zlý PIN dostane `NO` |
| 4 | Sériový protokol | hotové | `TRY`, `PROBE`, `MODE`, `RESET` |
| 5 | Únik viditeľný (histogramy pre 0 a 3 správne cifry oddelené o viac ako 3σ) | čiastočne | schody namerané na doske, histogramy s 3σ sme nerobili |
| 6 | Útok nájde PIN 5-krát z 5 | čiastočne | na doske je zaznamenaný 1 úspešný beh (`measurements/run-recover.log`), na emulátore prešiel každý beh, ktorý sme spustili |
| 7 | Obrana funguje | čiastočne | na doske je čas rovný, útok na zabezpečený režim na doske nie je zaznamenaný, na emulátore útok zlyhá |
| 8 | Krabička | hotové | vytlačená, zámok je v nej zložený, model v OpenSCAD |
| 9 | Strojové učenie s presnosťou nad 90 % | nehotové | len plán |

## Kritériá úspechu

| Kritérium | Stav |
|---|---|
| Rozdiel v čase medzi správnou a nesprávnou cifrou je merateľný a opakovateľný | splnené, 1,1 až 1,9 ms na cifru na doske |
| Nástroj nájde PIN omnoho rýchlejšie ako hrubá sila | splnené, 600 meraní (40 rôznych pokusov po 15) namiesto až 10 000 kombinácií |
| V zabezpečenom režime ten istý nástroj zlyhá | na emulátore splnené, na doske namerané rovné časy, samotný beh útoku chýba |
| Niekto mimo tímu postaví súpravu len podľa repozitára | neoverené |
