---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.392399+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "762268ef-ce09-46da-a58f-3abae2075f02"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "knowledge contribution"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "ST017 Ondrej Špánik – projekt PRJ042 Nightjar"


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Ondrej Špánik"

# Zoznam autorov – generuje skript
authors:
  - "Ondrej Špánik"
  - "Aymeric Portal"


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
modified: "2026-12-07 14:45"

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
origin_repo: ""

# URL pôvodného repozitára
origin_repo_url: ""

# Commit pôvodu
origin_commit: ""

# Branch pôvodu
origin_branch: ""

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
# ST017 — Knowledge Contribution

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

Toto deliverable je v systéme reprezentované ako **KNIFE** — samostatný
príspevok so štandardnou KNIFE štruktúrou (účel, princíp, aplikácia,
detailný článok, tipy, hodnota).

- [KC001](./KC001.md) — Zvuk v dreve: reproduktor, mikrofón a batéria v CNC frézovanom objekte

## KNIFE blog projektu Nightjar

Popri hlavnom príspevku vzniklo počas semestra 23 KNIFE zápisov, ktoré krok za krokom
dokumentujú vývoj dosky, krytu a rozpoznávania pískania. Všetky sú publikované na
[knifes.nightjar.gift/sk/knifes/](https://knifes.nightjar.gift/sk/knifes/).

| KNIFE | Téma | Autor |
|---|---|---|
| [KNIFE-000](https://knifes.nightjar.gift/sk/knifes/knife-000/) | Vytvorenie prvého Docusaurusu z obmedzených dát | Ondrej Špánik |
| [KNIFE-001](https://knifes.nightjar.gift/sk/knifes/knife-001/) | Komplikácie pri inštalácii Fritzingu | Ondrej Špánik |
| [KNIFE-002](https://knifes.nightjar.gift/sk/knifes/knife-002/) | Súčiastky z TME (v5), opravy simulátora a zobrazenia DPS | Ondrej Špánik |
| [KNIFE-003](https://knifes.nightjar.gift/sk/knifes/knife-003/) | DPS v1 → v4: zmenšiť, spevniť, vtesnať do vtáka | Ondrej Špánik |
| [KNIFE-004](https://knifes.nightjar.gift/sk/knifes/knife-004/) | v6: preč s mikrokontrolérom | Ondrej Špánik |
| [KNIFE-005](https://knifes.nightjar.gift/sk/knifes/knife-005/) | v7: ten istý obvod, lacnejšie súčiastky | Ondrej Špánik |
| [KNIFE-006](https://knifes.nightjar.gift/sk/knifes/knife-006/) | Verzie DPS v1–v7: opravy a náklady | Ondrej Špánik |
| [KNIFE-007](https://knifes.nightjar.gift/sk/knifes/knife-007/) | Dosky „L“: batériu nahrádza ESP32 | Ondrej Špánik |
| [KNIFE-008](https://knifes.nightjar.gift/sk/knifes/knife-008/) | v9 / v9L: zapískaj a vták spieva (ESP32 + mikrofón) | Ondrej Špánik |
| [KNIFE-009](https://knifes.nightjar.gift/sk/knifes/knife-009/) | v10 / v10L: CNN z PyTorchu na ESP32-S3 vo vtákovi (na preskúmanie) | Ondrej Špánik |
| [KNIFE-010](https://knifes.nightjar.gift/sk/knifes/knife-010/) | v11 / v11L: len nevyhnutné súčiastky; prečo MOSFET a regulátor ostávajú | Ondrej Špánik |
| [KNIFE-011](https://knifes.nightjar.gift/sk/knifes/knife-011/) | v12 / v12L: breadboard so 60 stĺpcami | Ondrej Špánik |
| [KNIFE-012](https://knifes.nightjar.gift/sk/knifes/knife-012/) | v12: bezpečnostné a stabilizačné prvky na skutočnom breadboarde | Ondrej Špánik |
| [KNIFE-013](https://knifes.nightjar.gift/sk/knifes/knife-013/) | v13 / v13L: mikrofón vypnutý, kým vták spieva, a všetko vypnuté pri pustenom tlačidle | Ondrej Špánik |
| [KNIFE-014](https://knifes.nightjar.gift/sk/knifes/knife-014/) | Kryt vtáka v2: konzultácia pri CNC, drevo z OBI / Hornbachu, model prispôsobený hranolu | Ondrej Špánik |
| [KNIFE-015](https://knifes.nightjar.gift/sk/knifes/knife-015/) | v14 / v14L: súčiastky, ktoré sa dajú objednať na Slovensku a v Česku | Ondrej Špánik |
| [KNIFE-016](https://knifes.nightjar.gift/sk/knifes/knife-016/) | v15FULL: nabíjanie s trvalo pripojeným článkom a recenzia v14 | Ondrej Špánik |
| [KNIFE-017](https://knifes.nightjar.gift/sk/knifes/knife-017/) | v16FULL: jedna hotová doska namiesto breadboardu | Ondrej Špánik |
| [KNIFE-018](https://knifes.nightjar.gift/sk/knifes/knife-018/) | Prvý funkčný breadboard | Ondrej Špánik |
| [KNIFE-019](https://knifes.nightjar.gift/sk/knifes/knife-019/) | Zvukový hardvér NightJar: hľadanie chyby a prechod na micro:bit V2 | Aymeric Portal |
| [KNIFE-020](https://knifes.nightjar.gift/sk/knifes/knife-020/) | Reťazec rozpoznávania pískania pre micro:bit V2 | Aymeric Portal |
| [KNIFE-021](https://knifes.nightjar.gift/sk/knifes/knife-021/) | Príprava micro:bitu V2: nahranie a test firmvéru NightJar | Aymeric Portal |
| [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/) | 7D NightJaru v Enterprise Architect: od cieľov po poučenia (D1–D7) | Ondrej Špánik |

## Navigácia
- [↩️ Späť](../index.md)
