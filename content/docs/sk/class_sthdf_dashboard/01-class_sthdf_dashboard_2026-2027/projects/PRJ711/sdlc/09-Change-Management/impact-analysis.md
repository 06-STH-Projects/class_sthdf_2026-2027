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
guid: "a155659b-9b10-48a6-8a79-d55abb4a603d"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Impact Analysis"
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
# 📈 Impact Analysis

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/09-ChangeManagement/impact-analysis.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/09-ChangeManagement/impact-analysis.md)

Zmena z [Change Request](change-request.md), commit `461b130` z 23. novembra 2026.

## Čo zmena zasiahla priamo

| Súbor | Rozsah zmeny v commite |
|---|---|
| `firmware/hacklock/hacklock.ino` | 75 riadkov: premenná `vulnerable`, `setMode`, `printMode`, klávesy `A` a `B`, príkazy `MODE` |
| `tools/attack/attack.py` | 27 riadkov: parameter `--mode`, odoslanie `MODE VULN` alebo `MODE SAFE` po pripojení |
| `docs/USAGE.md` | 22 riadkov: opis prepínača |

## Čo sa muselo upraviť potom

| Kedy | Čo | Prečo |
|---|---|---|
| 2. 12. 2026, Viktor | 3D stránka (`index.html`, `app.js`, `content.js`), jej README, hlavné README a snímka 3D stránky | Stránka opisovala dva firmvéry. Teraz má prepínač Learning a Hardened a klávesy `A` a `B` ako na doske. |
| 3. 12. 2026, Nazar | dashboard `tools/show` | Prepínač „Hardened mode“ posiela `MODE SAFE` pred útokom, bez prepínača za behu by nefungoval. |
| 6. 12. 2026, Viktor | `measurements/RESULTS.md`, `docs/hacklock-context.md`, `docs/diagrams.md` | Ešte opisovali `#define VULNERABLE`. `RESULTS.md` dostal poznámku, že merania sú zo starého firmvéru a samotné porovnanie sa nezmenilo. |

## Riziká a dopad na výsledky

Merania na doske vznikli 16. novembra, ešte pred touto zmenou. Kontroly samotné zmena nemenila, takže čísla platia aj pre nový firmvér. Overiť by to malo nové meranie.

Nové riziko: doska po každom otvorení portu naštartuje v slabom režime. Kto meria zabezpečený režim bez `--mode safe`, zmeria v skutočnosti slabý. Je to popísané v `docs/USAGE.md` a na stránke [User Guide](../08-operation/operations.md).

Prepínač za behu je zároveň slabina: režim môže zmeniť ktokoľvek pri klávesnici. Pre učebnú pomôcku to vadí menej ako nahrávanie firmvéru uprostred hodiny.
