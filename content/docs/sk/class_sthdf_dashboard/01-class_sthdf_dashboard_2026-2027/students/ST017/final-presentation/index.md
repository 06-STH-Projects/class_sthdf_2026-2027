---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.390890+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "73145fa0-b8c0-4714-98bc-dfd95638f6bb"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "final presentation"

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
# 🎬 ST017 — Final Presentation

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/zaverecna-prezentacia/](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/zaverecna-prezentacia/).

## 🔖 Stav projektu
*(doplním pred finálnou prezentáciou v januári 2027)*
- Čo funguje: …
- Čo nie / čo som zjednodušil: …
- Najväčšie prekvapenie počas výroby: …

## 🧩 Výstupy podľa SDLC / V-modelu
1. **Business požiadavky** – lelek, ktorý zavrčí, keď držíš tlačidlo a zapískaš; v pokoji nič neodoberá; nabíja sa bez rozoberania ([Requirements](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/poziadavky/))
2. **Top Level Architecture** – tlačidlo v napájaní → ESP32-S3 + MAX9814 → Q1 → DFPlayer Pro → R1 ∥ R2 → reproduktor; LiPo + TP4056 + F1 (v13) ([Architecture](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/navrh/diagram-architektury))
3. **Solution Architecture** – dve polovice zo smrekového hranola, kapsy pre všetky diely, USB kanál pod chvostom, hlavica tlačidla na švíku, bukové kolíky
4. **Analysis** – výber dreva podľa dostupných hranolov, prúdová bilancia, výber batérie a modulov ([Feasibility](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/analyza/studia-realizovatelnosti))
5. **Design** – rozmery, kapsy, mriežka, schéma v13 / v13L ([Design](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/navrh/))
6. **Implementation** – CAM, výroba, firmvér `whistle.ino`, kusovník v13 ([Implementation](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/implementacia/))
7. **Verification & Testing** – testy T-01 … T-08 a ich výsledky ([Testing](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/testovanie/))
8. **Operation** – návod na používanie a nabíjanie ([User Guide](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/dokumentacia/pouzivatelska-prirucka))

![V-model projektu](../img/v-model.svg)

## 🏆 Finálny produkt
- **Čo som reálne dodal:** *(doplním)* – finálny lelek zo smreka, drevená hlavica tlačidla, doska v13, model + CAM, firmvér, dokumentácia, KNIFE.
- **Ako to vyzerá:** *(fotky doplním)*; zatiaľ model:

![Lelek – model krytu v2](../img/iso_front_left.png)

- Demo naživo: držať tlačidlo, zapískať, lelek zavrčí; ukázať, že bez pískania a po pustení je ticho.
- Repo: [github.com/iairu/PRJ-042-Documentation](https://github.com/iairu/PRJ-042-Documentation)

## 🧭 Porovnanie s Project Summary
| Plán | Skutočnosť | Odchýlka a dôvod |
|---|---|---|
| finálny kus zo smreka do 7. 12. 2026 | … | … |
| v pokoji nič pod napätím | … | … |
| zvuk do 3 s po pískaní (odhad ≈ 1,8 s) | … | … |
| nabitie cez micro-USB pod chvostom | … | … |
| rozpočet do 70 € (elektronika v13 ≈ 35,77 €, drevo ≈ 6,56 €) | … | … |
| KNIFE publikovaný | … | … |

## ⏱️ Časovanie
- 10–12 minút prezentácia + Q&A
- Návrh rozloženia: 1 min zvuk + motivácia · 3 min výroba (hranol, CNC, dokončenie) · 3 min elektronika v13 (pískanie, všetko vypnuté po pustení) · 2 min testy a čísla · 2 min poučenia · Q&A

### Súčiastky v13

*Interaktívne karty súčiastok sú v pôvodnej dokumentácii: [knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/zaverecna-prezentacia/](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/student/zaverecna-prezentacia/).*

## 🎞️ Podklady na slajdy (aktualizované 2026-10-15)
- Vývoj dosky v1 → v13 a krytu v1 → v2 v skratke ([KNIFE blog](https://knifes.nightjar.gift/sk/knifes/)).
- „Čo som sa naučil“: zásoby obchodov riadia návrh (diely aj drevo); najprv odstrániť súčiastky, potom hľadať lacnejšie; spýtať sa obsluhy CNC skôr, než sa model dokončí.
- Namerané hodnoty z postaveného v13 (doplním): čas od stlačenia po zvuk, hlasitosť, úspešnosť rozpoznania pískania, nabíjací prúd a teplota.
- Otvorená bezpečnostná téma: nehorľavá výstelka kapsy článku (CR-05, R12).

---

## Navigácia
- [↩️ Späť](../index.md)
