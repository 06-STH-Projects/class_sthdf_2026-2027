---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.612813+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "dd4111df-8536-4211-965d-ece57b63482f"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Prototyp a obrazovky"
sidebar_position: 14

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Blotly — Prototyp a obrazovky"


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

[🏠 Domov](../../../../index.md) · [⬅️ Nahor](index.md) · [🌐 English](../../en/sdlc/05-design/prototype.md)

# 🖼️ UI – obrazovky displeja

Používateľské rozhranie tvorí jedno tlačidlo, OLED displej a dvojfarebná stavová LED. Obrazovky z reálneho prototypu:

[![Obrazovky prototypu](../../img/demo-strip.jpg)](../../video/blotly-demo.mp4)

| Stav | Text na displeji |
|------|------------------|
| Úvod | Sebum meter test / Insert CLEAN strip and press button |
| Referencia uložená | Reference saved / 841 lx / Now insert a sample |
| Výsledok | 142.7 % / dark 78 lit 1278 |
| Chyba senzora | BH1750 not found / Check SDA=6 SCL=7 / VCC=3V3, GND |

Všetky hlásenia firmvéru:

| Hlásenie na displeji | Význam |
|----------------------|--------|
| `BH1750 not found – Check SDA=6 SCL=7 – VCC=3V3, GND` | senzor sa pri štarte nenašiel, firmvér sa zastaví |
| `Sensor error` | chyba čítania senzora |
| `Too dark – Is the white LED on?` | referencia je príliš tmavá (rozdiel pod 20 lx), skontrolujte bielu LED a tranzistor |
| `SATURATED – Too much light` | senzor je presvietený, použite väčší rezistor (220 až 470 Ω) k LED |

![Chyba senzora](../../img/real-bh1750-not-found.jpg)
