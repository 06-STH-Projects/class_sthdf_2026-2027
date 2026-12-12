---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.341013+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "67fb9013-bf70-4020-891b-f3cf14164480"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "project outcomes"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "ST003 Nazar Bohach – projekt PRJ711 HackLock"


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Nazar Bohach"

# Zoznam autorov – generuje skript
authors:
  - "Nazar Bohach"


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
modified: "2026-12-12 15:00"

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
origin_repo: "devNazarBohach/ST-003-NazarBohach"

# URL pôvodného repozitára
origin_repo_url: "https://github.com/devNazarBohach/ST-003-NazarBohach"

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
# ST003 — Project Outcomes

> Prevzaté z dokumentácie projektu: [github.com/devNazarBohach/ST-003-NazarBohach/blob/main/content/docs/sk/sthdf/ST-003-NazarBohach/students/project-outcomes/index.md](https://github.com/devNazarBohach/ST-003-NazarBohach/blob/main/content/docs/sk/sthdf/ST-003-NazarBohach/students/project-outcomes/index.md).

*Stav po finálnej prezentácii (december 2026).*

## 🔖 Stav projektu
- **Works:** both variants on the **real ESP32** (switch at runtime, keys `A`/`B`); the attack tool recovered the PIN `1379` from timing alone in 601 attempts (16 Nov), the hardened variant answers in a flat ~10.4–10.8 ms; emulator; offline presentation dashboard (machine reveal, live keypad, human vs machine); enrollment of a PIN chosen by the audience; EA model with causal loops and before/after diagrams.
- **Also (team, merged into `main` through PR #1):** team 7Ds/SDLC pages with EA diagrams, breadboard photo, OpenSCAD enclosure, 3D web viewer with a simulated attack.
- **Presentation:** presented in December 2026; slides (pitch and full talk, with three business slides added through PR #2) in the team 3D web viewer, see [Pitch](../pitch-presentation/index.md).
- **Not yet:** measurement metadata (R2); rebuild test by someone outside the team.

## 🧩 Výstupy podľa SDLC / V-modelu
1. **Business požiadavky** – scope and success criteria: team repo `docs/scope.md`; [Goals](https://github.com/devNazarBohach/ST-003-NazarBohach/blob/main/content/docs/sk/sthdf/ST-003-NazarBohach/projects/7ds/01.D1-Management/01.Goals-Expectation/index.md)
2. **Top Level Architecture** – keypad → ESP32 → servo/LEDs; laptop ↔ ESP32 over serial: [D4 – Design](https://github.com/devNazarBohach/ST-003-NazarBohach/blob/main/content/docs/sk/sthdf/ST-003-NazarBohach/projects/7ds/04.D4-Design/index.md)
3. **Solution Architecture** – one sketch with a runtime variant switch, same `TRY`/`PROBE` protocol for board and emulator: [D4](https://github.com/devNazarBohach/ST-003-NazarBohach/blob/main/content/docs/sk/sthdf/ST-003-NazarBohach/projects/7ds/04.D4-Design/index.md), [PIN check before/after (EA)](https://github.com/devNazarBohach/ST-003-NazarBohach/blob/main/content/docs/sk/sthdf/ST-003-NazarBohach/projects/7ds/04.D4-Design/01.PinCheck-BeforeAfter/index.md)
4. **Analysis** – context and technology choices: [D3 – Analysis](https://github.com/devNazarBohach/ST-003-NazarBohach/blob/main/content/docs/sk/sthdf/ST-003-NazarBohach/projects/7ds/03.D3-Analysis/index.md); causal loops of the leak: [Systems thinking (EA)](https://github.com/devNazarBohach/ST-003-NazarBohach/blob/main/content/docs/sk/sthdf/ST-003-NazarBohach/projects/7ds/03.D3-Analysis/02.SystemsThinking-TimingLeak/index.md)
5. **Design** – pinout `docs/WIRING.md`; EA diagrams in the team repo (branch `feature/template`, `sdlc/03-Design`)
6. **Implementation** – firmware, emulator, tools: [D5](https://github.com/devNazarBohach/ST-003-NazarBohach/blob/main/content/docs/sk/sthdf/ST-003-NazarBohach/projects/7ds/05.D5-Implementation/index.md)
7. **Verification & Testing** – T1–T10, emulator and board: [D6](https://github.com/devNazarBohach/ST-003-NazarBohach/blob/main/content/docs/sk/sthdf/ST-003-NazarBohach/projects/7ds/06.D6-Verification-Testing/index.md); data: team repo [`measurements/RESULTS.md`](https://github.com/shot0071/brake-password/blob/main/measurements/RESULTS.md)
8. **Operation** – classroom demo with the dashboard (team repo `tools/show/`), rebuild guide (in progress)

## 🏆 Finálny produkt
- Repository: [shot0071/brake-password](https://github.com/shot0071/brake-password) (to be renamed `PRJ-711-HackLock`)
- Simulation: [Wokwi](https://wokwi.com/projects/476424977323738113)
- Board results and plot: team repo [`measurements/`](https://github.com/shot0071/brake-password/tree/main/measurements)
- Demo: shown live at the presentation on the real board (attack in mode `A` finds the PIN, in mode `B` it fails), instead of a recorded video
- Photo of the breadboard stand: team repo, branch `feature/template`, `sdlc/04-Implementation/img/breadboard.jpg`

## 🧭 Porovnanie s Project Summary

| Planned | Delivered so far |
|---|---|
| Two firmware variants | ✅ one sketch, two variants |
| Emulator | ✅ Python emulator over TCP, same protocol |
| Measurement tool + plots | ✅ emulator and real board |
| Hardware stand + enclosure | ✅ breadboard stand; ✅ enclosure designed (OpenSCAD) and printed in FabLab |
| Live demo for an audience | ✅ runtime switch, enrollment, offline dashboard (not planned at the start) |
| Model of the problem in the course tools | ✅ Sparx EA + LemonTree (not planned at the start) |
| Demo video | replaced by a live demo on the real board |
| Rebuild by an outsider | ⏳ |
| Stretch: attack detection | not started (only after S1–S4) |
