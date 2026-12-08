---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "03635706-03e9-4a66-92bd-243473efcf6f"
dao: "class_sthdf_dashboard"
title: "09 Change Management"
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
sidebar_position: 9
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# 09-Change Management

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

- [Change log – chronológia](./change-log.md)
- [Change requesty CR-01 … CR-09](./change-request.md)
- [Analýza dopadov](./impact-analysis.md)
- [Poučenia – dobrá a zlá prax](./lessons-learned.md)
- [Ďalšie kroky](./next-steps.md)

**Navigation:** [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)

## Ako sa projekt menil

```mermaid
timeline
  title Nightjar – hlavné zmeny (2026)
  September : dokumentácia a prvé dosky v1 – v5 : kryt Nightjar v1
  Október : v6 tlačidlo v napájacej vetve : v8 tepelná poistka : v9 – v13 pískanie cez ESP32-S3 : kryt v2 zo smrekového hranola : v16 XIAO ESP32-S3 s I2S zvukom
  November : prvý funkčný breadboard a 3D tlač tela : zlyhanie mikrofónu INMP441 : prechod na micro:bit V2 : DS-CNN V4 a firmvér
  December : model 7Ds v Enterprise Architect : záverečná prezentácia : drevená edícia v SmartLabe
```

## Najväčšie zmeny a ich dôvody

| Zmena | Dôvod | Dopad |
|---|---|---|
| Vymeniteľný článok → nabíjanie v tele | tvar vtáka, zásoby obchodov | USB port pod chvostom, vrstvy požiarnej ochrany |
| Mikrokontrolér preč, tlačidlo v napájacej vetve (v6) | jednoduchosť | 13 → 4 súčiastky, nula v pokoji bez firmvéru |
| Pískanie ako druhá podmienka (v9) | interakcia | späť mikrokontrolér, mikrofón, spínanie prehrávača |
| Bukové dosky → smrekový hranol (kryt v2) | dostupné drevo, konzultácia s obsluhou CNC | veľkosť vtáka 313 × 113 × 100 mm, hrubšie steny |
| Vlastná doska → XIAO ESP32-S3 (v16) | rýchly štart, menej súčiastok | I²S mikrofón a zosilňovač, bez DFPlayera a TP4056 |
| ESP32-S3 → micro:bit V2 | zlyhanie snímania INMP441, cena logistiky | jedna doska, model prepracovaný do 128 kB RAM |
| Goertzelov detektor → DS-CNN | spoľahlivosť (stály tón 2 kHz spúšťal detektor) | dataset, tréning, INT8 export |
| Jeden kus → produkt s dvoma edíciami | komerčný potenciál | analýza trhu, SWOT, ziskovosť, 3D tlač |

## Proces

1. Nápad alebo problém sa zapíše do [záznamu zlepšení](../08-operation/improvement-log.md) alebo ako change request.
2. Change request dostane dopad na **rozsah, čas, náklady a riziko** ([analýza dopadov](./impact-analysis.md)).
3. Rozhodnutie v tíme; pri dopade na míľniky konzultácia s vyučujúcim, pri dopade na kryt s obsluhou CNC.
4. Zápis do [change logu](./change-log.md), úprava dokumentácie a KNIFE príspevok.

**Point of no return:** po frézovaní sa kapsy už nedajú zmenšiť – zmeny s dopadom na kapsy musia byť
uzavreté pred CNC. Elektronika a firmvér sa dajú meniť aj neskôr.

## Poučenia

![D7 – Lessons Learned (Enterprise Architect)](../../img/nightjar_7d_d7_lessons.png)

- **Ponechať:** RAM buffer union drží pamäť pod 128 KiB; boot INT8 golden self-test chytá regresie;
  N-okenný debounce potláča falošné pískanie; generovať dosku aj kryt skriptom a overovať nezávisle;
  pýtať sa obsluhy CNC skôr, než je model hotový.
- **Vyhnúť sa:** vlastná doska s mnohými ručnými spojmi; ladenie cez CODAL `printf` bez `%u/%l`;
  nestatické objekty v prerušeniach; overovať dostupnosť dielov až po návrhu.

Podrobne: [Poučenia](./lessons-learned.md), [Ďalšie kroky](./next-steps.md).
