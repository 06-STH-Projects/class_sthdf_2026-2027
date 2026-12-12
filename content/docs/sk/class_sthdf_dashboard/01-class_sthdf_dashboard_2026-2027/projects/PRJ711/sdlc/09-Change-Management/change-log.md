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
guid: "8c86b9a2-993e-4674-ba93-e8159801b689"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Change Log"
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
# 📝 Change Log

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/09-ChangeManagement/change-log.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/09-ChangeManagement/change-log.md)

Podľa `git log` na vetve `feature/template`, zoskupené podľa dňa.

| Dátum | Kto | Čo sa zmenilo |
|---|---|---|
| 28. 9. 2026 | Mykola | Založil repozitár. |
| 19. 10. 2026 | Nazar, Mykola | Prvý firmvér pre Wokwi (slabá aj zabezpečená kontrola), README a rozsah projektu, odhad ceny. |
| 26. 10. 2026 | Viktor | Prechod na šablónu kurzu, vygenerované sekcie kurzu, prvé diagramy. |
| 31. 10. 2026 | Viktor | Diagramy z Enterprise Architect na stránkach požiadaviek a architektúry, priečinok projektu premenovaný na PRJ-711-HackLock. |
| 2. 11. 2026 | Nazar | Firmvér, emulátor, nástroje na meranie, súbory pre Wokwi a dokumentácia. |
| 7. 11. 2026 | Nazar | Parameter `--secret` pre meranie zabezpečeného režimu. |
| 16. 11. 2026 | Nazar, Viktor | Merania na doske a `selftest.py`, riadok `RESULT` vo firmvéri, `live.py` a `monitor.py`, firmvér predvolene v slabom režime. Fotka zapojenia a výsledky na stránke. |
| 23. 11. 2026 | Nazar | Režim sa prepína za behu klávesmi `A` a `B` alebo príkazmi `MODE VULN` a `MODE SAFE`, `attack.py` dostal `--mode`. |
| 2. 12. 2026 | Viktor | Krabička a modely dielov v OpenSCAD, 3D stránka, logo, postup na GitHub Pages, 3D stránka upravená na prepínač režimu. |
| 3. 12. 2026 | Nazar | Nastavenie nového kódu klávesom `C`, príkaz `PROBE`, dashboard `tools/show` s kartami Live keypad a Human vs machine. |
| 6. 12. 2026 | Viktor | 3D stránka a README pre `PROBE` a nový kód, model v Enterprise Architect, prezentácia v 3D stránke, overené zdroje, stránky Project Outcomes a prezentácií. |
