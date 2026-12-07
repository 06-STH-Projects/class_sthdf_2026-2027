---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "fb85ea98-cf87-4478-b659-44c20e0203a1"
dao: "class_sthdf_dashboard"
title: "test cases"
description: "PRJ042 Nightjar – interaktívny vták bez klietky, ktorý odpovedá na pískanie"
author: "Ondrej Špánik"
authors:
  - "Ondrej Špánik"
  - "Aymeric Portal"
category: "project"
type: "sdlc"
priority: ""
tags: ["sthdf", "sdlc", "nightjar", "prj042"]
locale: "sk"
created: "2026-12-07 14:45"
modified: "2026-12-07 14:45"
status: "published"
privacy: "public"
rights_holder_content: "Ondrej Špánik, Aymeric Portal"
rights_holder_system: "CAA / KNIFE / LetItGrow"
license: "CC-BY-NC-SA-4.0"
disclaimer: "Use at your own risk. Methods provided as-is; participation is voluntary and context-aware."
copyright: "© 2026 Ondrej Špánik, Aymeric Portal"
origin_repo: "iairu/PRJ-042-Documentation"
origin_repo_url: "https://github.com/iairu/PRJ-042-Documentation"
origin_commit: "a294c86"
origin_branch: "main"
origin_system: "CAA"
origin_author: "Ondrej Špánik"
origin_imported_from: "https://knifes.nightjar.gift"
origin_import_date: "2026-12-07"
fm_reserved1: ""
fm_reserved2: ""
sidebar_position: 2
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Testovacie prípady

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/testovanie/testovacie-pripady](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/testovanie/testovacie-pripady)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

| ID | Názov | Kroky | Očakávaný výsledok | Súvisí s |
|---|---|---|---|---|
| T-01 | Prehranie zvuku | 1. nabitý článok, 2. držať tlačidlo, zapískať, 3. počúvať z 5 m v tichej miestnosti | zvuk začne, hrá celých 6 s, zrozumiteľný, bez chrčania; potom znova počúva | BR-2, NFR-3 |
| T-02 | Odozva | stopky od stlačenia po pripravenosť a od pískania po prvý zvuk, 5 opakovaní | pískanie → zvuk pod 3 s (odhad od stlačenia ≈ 1,8 s) | NFR-4 |
| T-03 | Pokojový stav | pustiť tlačidlo (aj počas vrčania); multimeter za tlačidlom a odber z článku | za tlačidlom 0 V do 1 ms, zvuk okamžite zmĺkne; odber z článku v µA | NFR-1, BR-4 |
| T-03b | Odber pri počúvaní a hraní | multimeter (mA) v sérii s článkom | počúvanie ≈ 0,1 A, hranie ≈ 0,2–0,25 A; ESP32-S3 sa neresetuje | NFR-2 |
| T-04 | Rozobratie a zloženie | rozpáčiť polovice v zárezoch na spodku, znova zatvoriť na kolíky | bez poškodenia, bez škáry, polovice držia | BR-6, NFR-6 |
| T-05 | Nabíjanie | micro-USB pod chvostom, tlačidlo pustené; ampérmeter a teplomer | ≈ 0,36 A, nabíjačka a článok bez prehriatia, plné nabitie za 1,5–2 h | BR-3, NFR-7 |
| T-06 | Výmena nahrávky a firmvéru | rozobrať polovice, nahrať nový `/lelek.mp3` cez USB-C prehrávača (bez článku), firmvér cez USB-C ESP32-S3 | nový zvuk hrá, firmvér beží | NFR-9 |
| T-07 | Falošné spustenie | držať tlačidlo: reč, tlieskanie, hudba bez pískania, prehratie vlastného vrčania, stály tón 2 kHz | nič nespustí, okrem stáleho tónu 2 kHz (známe obmedzenie, zapísať) | NFR-4b, US-4 |
| T-08 | Tlačidlo | 200 stlačení hlavice na chrbte | hlavica sa voľne vracia, SW1 spína vždy | US-5 |
| T-09 | Opakovateľnosť | 50 prehraní za sebou s 10 s pauzou | všetkých 50 zahrá; zapísať pokles napätia článku | NFR-2 |
| T-10 | Bezpečnosť – izolácia a poistka | pred zatvorením: odpor + / − článku ↔ drevo; prechod F1; vizuálna kontrola bužírok a kaptonu | odpor nekonečný; F1 v obvode; žiadny holý vodič | NFR-7b |
| T-11 | Pokles napätia | osciloskop alebo multimeter s min. hodnotou na VIN prehrávača a na 3,3 V počas hlasných špičiek | VIN nad 3,3 V (C1), 3,3 V stabilné, ESP32-S3 bez resetu | NFR-3 |

**Navigation:** [⬆️ Testing & Verification](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
