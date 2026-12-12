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
guid: "e140a76f-93f9-4881-90b7-474a1ebaff43"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "User Guide"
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
# 📗 User Guide

**Autori:** Viktor Hutsuliak (ST005) – dokumentácia, Nazar Bohach (ST003) – firmvér a bezpečnosť, Mykola Malesh (ST028) – výroba

> Prevzaté z dokumentácie projektu: [github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/08-Documentation/user-guide.md](https://github.com/shot0071/brake-password/blob/main/content/docs/sk/sthdf/PRJ-711-HackLock/projects/sdlc/08-Documentation/user-guide.md)

## 1. Postav zámok

Zapoj dosku podľa stránky [Setup Instructions](../06-implementation/setup-instructions.md) a nahraj firmvér. Ak dosku nemáš, preskoč na emulátor v tom istom návode.

## 2. Vyskúšaj zámok rukou

| Na klávesnici | Čo sa stane |
|---|---|
| `1379` a `#` | servo otvorí veko a po 1,5 sekundy ho zatvorí |
| zlé 4 cifry a `#` | rozsvieti sa červená LED |
| `*` | vymaže, čo si zadal |
| `A` | slabý režim (doska v ňom štartuje) |
| `B` | zabezpečený režim |
| `C`, 4 cifry a `#` | nový kód, platí do reštartu |

## 3. Spusti útok

Zatvor Serial Monitor a v `tools/attack` spusti:

```bash
python attack.py --target serial:COM3:115200 recover --length 4 --mode vuln
```

Útok skúša pre každú pozíciu cifry 0 až 9, každú 15-krát, a nechá si tú, pri ktorej zámok odpovedal najpomalšie. Potom to zopakuj s `--mode safe`. Útok tentoraz tipne nesprávny PIN.

## 4. Prečítaj výsledky

Riadok `position 1: '1'  (  4078.5 us, +1154.0 us over 2nd)` znamená: na prvej pozícii vyhrala cifra 1, jej medián bol 4078,5 µs a bola o 1154 µs pomalšia ako druhá najlepšia. Veľký náskok znamená, že si útok je istý. V zabezpečenom režime sú náskoky malé a cifry náhodné.

Graf z `plot.py` má na vodorovnej osi počet správnych cifier na začiatku a na zvislej medián času. Slabý režim tvorí schody, zabezpečený rovnú čiaru. Postup na graf je v [docs/USAGE.md](https://github.com/shot0071/brake-password/blob/main/docs/USAGE.md).

## 5. Ukáž to triede

Dashboard pre projektor sa spúšťa v `tools/show` príkazom `python server.py --target serial:COM3:115200` a otvára sa na `http://127.0.0.1:8000/`. Karta Machine reveal spustí útok a ukazuje stĺpce pre každú cifru, Live keypad ukazuje čas pokusov zadaných na klávesnici a Human vs machine porovná, koľko pokusov potrebuje človek a koľko útok.

Bez dosky môžeš všetko vyskúšať aj na 3D stránke: `python3 -m http.server -d tools/web3d/site 8000` a `http://localhost:8000`. Tam je všetko simulácia.

## Časté problémy

Port je obsadený: zatvor Serial Monitor. Výsledky vyzerajú ako zo slabého režimu, aj keď si stlačil `B`: otvorenie portu dosku reštartuje, použi `--mode safe`. Doska sa reštartuje pri pohybe serva: napájaj servo z vlastného zdroja 5 V so spoločnou zemou.
