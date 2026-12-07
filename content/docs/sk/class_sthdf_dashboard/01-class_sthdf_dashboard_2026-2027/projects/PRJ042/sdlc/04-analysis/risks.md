---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "d7a03ace-456e-4f29-bf87-0f8b9788f791"
dao: "class_sthdf_dashboard"
title: "risks"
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
sidebar_position: 4
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Riziká

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d1-riadenie/rozhodnutia/rizika/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d1-riadenie/rozhodnutia/rizika/)

Pravdepodobnosť (P) a dopad (D) 1–3; skóre = P × D.

| ID | Riziko | P | D | Skóre | Opatrenie |
|---|---|---|---|---|---|
| R1 | Vytrhnuté vlákna smreka / zlomená fréza pri 3D frézovaní | 2 | 2 | 4 | ostré nástroje; krok 0,2 mm; sanding sealer; rezervná polovica z hranola |
| R2 | Diely prídu neskoro alebo sa vypredajú | 2 | 2 | 4 | SK/CZ obchody; objednať naraz; ceny s dátumom |
| R3 | Rozmery ESP32-S3 dosky a výšky dielov sa líšia od predpokladov | 2 | 2 | 4 | zmerať pred CAM; upraviť čísla v `nightjar_v2.py` |
| R4 | Zubový spoj alebo hrča v polotovare | 2 | 2 | 4 | vybrať úsek hranola; 2,5 m hranol = 3 vtáky + rezerva |
| R5 | Firmvér: falošné spustenie (stály tón 2 kHz) alebo nerozpozná pískanie | 2 | 2 | 4 | test T-07; ladenie `TONAL`, `HOLD`; neskôr CNN (KNIFE-009) |
| **R6** | **Li-ion incident (skrat, prehriatie, požiar) v drevenom tele** | 1 | 3 | 3 | chránený článok; F1 77 °C; nabíjanie 0,36 A len s pusteným tlačidlom; izolované spoje; steny ≥ 6 mm – viď [D4 Design](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d4-navrh/) |
| R7 | Nedostupná CNC fréza v potrebnom týždni | 2 | 2 | 4 | rezervovať bloky vopred; záložná dielňa |
| R8 | Hlavica tlačidla sa zasekne alebo nestláča SW1 | 1 | 2 | 2 | skúška na sucho; 3D tlač ako záloha |
| R9 | Šev polovíc viditeľný / škára | 2 | 1 | 2 | rovná hobľovaná plocha; registračné kolíky; test na sucho |
| R10 | Časová tieseň pred M6 (skúšky, iné predmety) | 2 | 2 | 4 | rezerva 1 týždeň; minimum = funkčná elektronika + jeden vyfrézovaný kus |
| R11 | Nahrávka bez vhodnej licencie | 1 | 2 | 2 | CC BY / BY-NC z xeno-canto; zapísať zdroj |
| R12 | Nabíjačka a LiPo v dreve bez nehorľavej výstelky | 1 | 3 | 3 | rozhodnúť o výstelke pred CNC (kapsy +0,5–1 mm) |
| R13 | Hodnoty sú simulácie: časy štartu, odbery, hlasitosť | 2 | 2 | 4 | breadboard a merania pred CNC |
| R14 | Programovanie v13 vyžaduje rozobratie | 2 | 1 | 2 | firmvér dotiahnuť pred zatvorením; polovice rozoberateľné |

**Navigation:** [⬆️ Analysis](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
