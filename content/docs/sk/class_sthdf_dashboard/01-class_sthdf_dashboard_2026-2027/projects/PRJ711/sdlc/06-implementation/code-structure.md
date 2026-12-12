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
guid: "cc6b9638-f2be-4656-bd64-98eb4431191f"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Code Structure"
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
# 🧱 Code Structure

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/04-Implementation/code-structure.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/04-Implementation/code-structure.md)

## Priečinky

```text
firmware/hacklock/hacklock.ino      firmvér zámku (Arduino, ESP32)
firmware/hacklock/sketch_nov08a/    test rozloženia klávesnice ("map test")
tools/attack/                       útok a meranie v Pythone
  attack.py                           recover a measure
  plot.py                             graf z CSV
  selftest.py                         celý experiment na emulátore
  live.py                             ručné pokusy s časom a pruhom
  monitor.py                          len číta port, ukazuje čas pokusov z klávesnice
tools/emulator/emulator.py          zámok v Pythone cez TCP, bez hardvéru
tools/show/                         dashboard pre projektor (server.py, index.html)
tools/web3d/                        3D stránka (build.py, export.scad, site/)
hardware/enclosure/                 krabička v OpenSCAD
hardware/parts/                     modely dielov pre 3D stránku
measurements/                       merania z dosky a z emulátora, RESULTS.md
docs/                               USAGE.md, WIRING.md, scope.md, diagrams.md, uml/, talk/
wokwi/                              projekt pre simulátor Wokwi
content/, core/, config/, mk/, publishing/   šablóna kurzu (Docusaurus)
```

## Firmvér (`hacklock.ino`)

| Funkcia | Čo robí |
|---|---|
| `checkPin` | Porovná vstup s uloženým kódom. V slabom režime skončí pri prvej zlej cifre a po každej správnej čaká 1500 µs. V zabezpečenom zbiera rozdiely cez XOR a OR a rozhodne až na konci. |
| `timedCheck` | Overí dĺžku vstupu (presne 4 znaky), zavolá `checkPin` a zmeria čas kontroly. V zabezpečenom režime potom čaká, kým od začiatku neuplynie 8000 µs. |
| `handleAttempt` | Pokus z klávesnice alebo z `TRY`. Vypíše `OK` alebo `NO`, otvorí veko alebo rozsvieti LED a vypíše riadok `RESULT`. |
| `handleProbe` | Pokus z `PROBE`. Rovnaké časovanie, ale len riadok `RESULT`, servo ani LED sa nepohnú. |
| `openLock`, `denyLock` | Najprv vypíšu odpoveď, potom zapnú servo alebo LED. Vypnutie riadi `serviceOutputs` v `loop`, takže doska na nič nečaká. |
| `setMode`, `printMode` | Prepnú režim a vypíšu `MODE: VULNERABLE` alebo `MODE: HARDENED`. |
| nastavenie kódu v `loop` | Po klávese `C` zbiera 4 cifry do `enrollBuf` a po `#` ich skopíruje do `secret`. Kód je len v RAM. `RESET` vráti `1379`. |

## Útok (`attack.py`)

| Funkcia | Čo robí |
|---|---|
| `open_target` | Otvorí cieľ `tcp:host:port` (emulátor) alebo `serial:port:baud` (doska). |
| `TcpTransport`, `SerialTransport` | Pošlú `TRY` alebo `PROBE` a zmerajú čas do prvej odpovede cez `time.perf_counter`. Sériový port po otvorení počká 2 sekundy na reštart dosky. |
| `timed_median` | Pošle ten istý pokus N-krát (štandardne cez `PROBE`) a vráti medián času. |
| `recover` | Pre každú pozíciu skúsi cifry 0 až 9, zvyšok doplní nulami a nechá si najpomalšiu. Na konci pošle jeden `TRY` na overenie. Štandardne 15 opakovaní. |
| `measure` | Pre 0 až 4 správne cifry na začiatku poskladá pokus a zmeria ho N-krát (štandardne 40). Výsledok zapíše do CSV. |
| `main` | Spracuje argumenty. Pri `--mode vuln` alebo `--mode safe` najprv pošle `MODE VULN` alebo `MODE SAFE`. |

Emulátor (`emulator.py`) má funkcie `check_vulnerable`, `check_hardened` a `handle_attempt`, ktoré robia to isté ako firmvér, len s čakaním v Pythone.
