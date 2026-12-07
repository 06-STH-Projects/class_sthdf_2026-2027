---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "9cb5bdbc-2d28-4b0d-b3c0-f062a4c94002"
dao: "class_sthdf_dashboard"
title: "analysis notes"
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
sidebar_position: 3
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Analýza zdrojov, dostupnosti a bezpečnosti

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d3-analyza/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d3-analyza/) · [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d3-analyza/zdroje/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d3-analyza/zdroje/)

## D3 – Analysis

Zdroje, analýzy a vstupy projektu **LELEK**.

- [01 Resources](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d3-analyza/zdroje/) – ľudia, čas, financie, dielňa, znalosti
- [02 Market Analysis](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d3-analyza/analyza-trhu/) – cieľový trh, konkurencia, jednotková ekonomika, prienik

### Kľúčové analýzy (podrobne v SDLC)
- [Prúdová bilancia a nabíjanie](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/analyza/studia-realizovatelnosti) – LiPo 500 mAh, ESP32-S3 + prehrávač, C1, R_PROG.
- [Drevo a veľkosť vtáka](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/analyza/studia-realizovatelnosti#drevo-a-cnc) – hranoly v OBI / Hornbachu.
- [Analýza dopadov zmien](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/riadenie-zmien/analyza-dopadov).
- **Bezpečnostná analýza Li-ion v dreve** – čo sa môže pokaziť a čo tomu bráni:

| Príčina | Následok | Bariéra 1 | Bariéra 2 | Bariéra 3 |
|---|---|---|---|---|
| skrat na vodičoch / doske | veľký prúd, prehriatie | ochranný obvod v článku (protected) | izolované vodiče, bužírka, kapton | tlačidlo v batériovej vetve – v pokoji nič pod napätím |
| hlboké vybitie → poškodený článok | riziko pri ďalšom nabíjaní | ochranný obvod článku | TP4056 s ochranou | návod: nabiť, keď prestane reagovať |
| prehriatie článku (vonkajší zdroj tepla, chyba) | tepelný únik | tepelná poistka F1 77 °C odpojí | steny ≥ 6,4 mm | nehorľavá výstelka (otvorené, R12) |
| nabíjanie veľkým prúdom | prehriatie článku v dreve | R_PROG 3,3 kΩ → 0,36 A (0,7 C) | nabíjanie len s pusteným tlačidlom | pod dohľadom, na nehorľavom podklade |

### Analýza dostupnosti
| Čo | Zistenie | Dôsledok |
|---|---|---|
| Diely (techfun.sk, LaskaKit) | ESP32-S3 N8R2, MAX9814, IRLB4030, DFPlayer Pro, LiPo 503035 skladom; MCP1700 nie | U3 a C3 od distribútora |
| Tepelná poistka | HESTORE TZ-D-077 0,82 € | F1 |
| Drevo (OBI, Hornbach, 14. 10.) | v hrubých prierezoch len smrek / jedľa (buk 20 × 20, dub 40 × 40) | smrekový KVH Si 60 × 120 → vták 313 × 113 × 100 mm |
| CNC dielňa | portálová fréza 2500 × 1250 × 150 mm, obsluha | prídavky 3 / 10 mm, R4, dve upnutia |

### Model v Enterprise Architect

#### D3 – Problem & Context Analysis

Tri fakty vedú k problému a z neho k základnému poznatku.

![D3 – Problem & Context Analysis](../../img/nightjar_7d_d3_problem.png)

- 1 z 9 druhov vtákov je ohrozený (BirdLife 2025).
- 61 % druhov vtákov má klesajúcu populáciu.
- 2–9 % ľudí pozoruje vtáky, no vtáky sa chovajú v klietkach.
- **Problém:** užívať si prítomnosť vtákov bez zajatia?
- **Poznatok:** interaktívny vták bez klietky.

Zdroj: balík **7D – Nightjar** v modeli Enterprise Architect, podrobne v [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/).

## Resources

| Zdroj | Dostupné | Potrebné | Medzera / riešenie |
|---|---|---|---|
| **Ľudia** | ja (1 osoba); konzultácie vyučujúci, obsluha CNC | ~90 h práce | – |
| **Čas** | 6–8 h / týždeň, 13 týždňov | 90 h | rezerva 1 týždeň; minimum = funkčná elektronika + jeden vyfrézovaný kus |
| **Financie** | vlastné, limit 70 € | ≈ 55–60 € ([kusovník](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/pouzite-technologie)) | elektronika v13 ≈ 35,77 € + U3, C3; drevo ≈ 6,56 € |
| **Dielňa** | CNC fréza (rezervácie), obsluha | 2 upnutia × 2 polovice | rezervovať vopred; záložná dielňa |
| **Nástroje** | PC, USB káble | + spájkovačka, multimeter; frézy Ø 8, Ø 3 guľová, vrtáky Ø 8,2 a Ø 3,5 | spájkovačku a multimeter kúpiť / požičať; frézy overiť v dielni |
| **Znalosti** | Arduino / ESP32, Git, Docusaurus, Python | CAM vo Fusion, CNC obsluha, dokončovanie dreva, Li-ion bezpečnosť | konzultácia v dielni; tutoriály Fusion Manufacture; KNIFE komunity |
| **Materiál** | – | smrekový hranol 60 × 120, bukové kolíky, moridlo, vosk, lak | Hornbach / OBI |
| **Dáta** | xeno-canto (nahrávky), datasheety | 1 nahrávka CC | vybrať do M3 |

**Navigation:** [⬆️ Analysis](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
