---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "343173ab-2f73-47ba-8b44-af34f14f2b79"
dao: "class_sthdf_dashboard"
title: "07 testing verification"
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
sidebar_position: 7
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# 07-Testing & Verification

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

- [Test report a QA výstupy](./test-report.md)
- [Testovacie prípady T-01 … T-11](./test-cases.md)
- [QA checklist](./qa-checklist.md)

**Navigation:** [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)

## Nasadenie zariadenia, testovanie a validácia

Testovanie prebieha vo vrstvách: čo sa dá overiť lacno a skoro (simulácia, model na PC), overuje sa pred
nákupom dielov a pred nevratnými krokmi (frézovanie, zatvorenie polovíc).

![D6 – Verification & Testing (Enterprise Architect)](../../img/nightjar_7d_d6_verification.png)

| Čo sa overuje | Ako |
|---|---|
| INT8 model | golden self-test pri štarte (boot PASS) |
| Zvuková vstupná časť | zhoda s golden vektormi medzi Pythonom a C++ |
| Mikrofón | peak / RMS brána podľa hladiny šumu |
| End-to-end | pískanie → odpoveď reproduktora |
| Napájanie | výdrž na batérie a časový limit vypnutia |

## Výsledky rozpoznávania pískania

| Položka | Výsledok |
|---|---|
| DS-CNN V4, vyvážená presnosť na validácii | 0,99 na čistých dátach / 1,00 na simulovanom micro:bite |
| Odložená testovacia množina (firmvérový model, okno 1,25 s) | 100 % pre čisté podmienky, menovitý aj záťažový simulovaný micro:bit |
| Rozpoznávanie v reálnom čase z mikrofónu PC | funguje pri prahu 0,97 |
| Export INT8 | overený voči modelu FP32 |
| Vstupná časť v C++ a runtime modelu | overené testami so zlatými vektormi |
| Firmvér | skompilovaný pre micro:bit V2, rozloženie pamäte auditované |
| Živá ukážka | rozpoznávanie pískania na skutočnom micro:bite v záverečnej prezentácii |

Podmienky micro:bitu v testoch modelu sú **simulované**. Na skutočnej doske ostáva zmerať:

| Čo overiť | Navrhovaný test |
|---|---|
| Skutočné správanie mikrofónu | pískať z rôznych vzdialeností a rôzne hlasno |
| Skutočná latencia | čas od pískania po odpoveď vtáka |
| Falošné rozpoznania | držať tlačidlo bez pískania: reč, ventilátor, klávesnica, hudba |
| Konečný prah | porovnať nezachytené pískania s falošnými rozpoznaniami |
| Stabilita | opakovať cyklus počúvanie / odpoveď počas dlhého sedenia |

![Živá ukážka rozpoznávania pískania](../../presentation/img/slide-08-whistle.jpg)

## Diagnostika zvukového hardvéru (ESP32-S3)

| Podozrivá príčina | Pozorovanie | Stav |
|---|---|---|
| Porucha ESP32 | riadiaca jednotka fungovala správne | vylúčené |
| Reťazec strojového učenia | úspešné rozpoznanie skutočného pískania | overené |
| Nesprávna hodnota rezistora (10 Ω namiesto 10 kΩ) | po oprave problém pretrval | nie hlavná príčina |
| Nestabilné spoje modulov | po prispájkovaní problém pretrval | nie hlavná príčina |
| Subsystém snímania INMP441 | surový buffer zostal nulový (0 / 512 vzoriek) | hlavná oblasť chyby |

Podrobne: [hľadanie chyby a prechod na micro:bit](../06-implementation/hardware-debugging.md).

## Testy pôvodnej dosky (v13)

Kolo 0 – simulácia a automatické kontroly – prešlo: spoje breadboardu aj DPS zodpovedajú schéme (12 / 12),
simulácia ngspice vo všetkých stavoch, Python model detektora rozozná pískanie po 0,26 s a ignoruje šum, reč
a tlieskanie; známe obmedzenie je stály tón 2 kHz. Hardvérové kolá pre v13 sa po prechode na micro:bit
nerobili. Podrobne: [Test report](./test-report.md).

![V-model projektu](../../img/v-model.svg)

## Verifikácia vs. validácia

- **Verifikácia** (robíme to správne?): testy proti nefunkčným požiadavkám.
- **Validácia** (robíme správnu vec?): ľudia, ktorí vtáka nepoznajú, ho podržia, zapískajú a povedia, čo
  počuli. Ak povedia „vták“ a pískanie im príde prirodzené, pointa funguje.

## Vyplnená šablóna 7Ds v Enterprise Architect

Export z balíka **PRJ-042 / NightJar** v triednom modeli Enterprise Architect (úplná šablóna 7Ds, D1–D7), vyplnený podľa dokumentácie projektu v decembri 2026. Všetky diagramy: [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/).

![D6 – Testovacie prípady T-01…T-11, každý previazaný s overovanou požiadavkou](../../img/ea/nightjar_ea_d6_tests.png)

*D6 – Testovacie prípady T-01…T-11, každý previazaný s overovanou požiadavkou*
