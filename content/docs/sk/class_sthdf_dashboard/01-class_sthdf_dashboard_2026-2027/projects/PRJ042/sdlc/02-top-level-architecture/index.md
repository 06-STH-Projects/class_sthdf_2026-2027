---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "fa196c20-0a5f-43d4-a98c-67c76a8caf82"
dao: "class_sthdf_dashboard"
title: "02 top level architecture"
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

# 02-Top Level Architecture

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

**Navigation:** [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)

Nightjar je samostatné zariadenie: všetko – snímanie, rozhodovanie aj odpoveď – sa deje v tele vtáka.
Neexistuje server, cloud ani aplikácia.

## Kontext systému

```mermaid
flowchart LR
  U(["Používateľ"])
  subgraph N["Nightjar – telo vtáka (3D tlač / drevo)"]
    BTN["Tlačidlo<br/>(napájanie / prebudenie)"]
    MIC["Mikrofón"]
    MCU["Mikrokontrolér<br/>log-Mel + DS-CNN INT8"]
    SPK["Zosilňovač + reproduktor"]
    PWR["Napájanie<br/>(batérie / USB)"]
  end
  PC["Počítač<br/>(nahranie firmvéru cez USB)"]
  U -- "drží" --> BTN
  U -- "píska" --> MIC
  BTN --> MCU
  MIC -- "zvuk" --> MCU
  MCU -- "odpoveď vtáka" --> SPK
  SPK -- "hlas vtáka" --> U
  PWR --> MCU
  PC -. "firmvér .hex" .-> MCU
```

## Bloky

| Blok | Úloha | Realizácia (aktuálna) | Realizácia (pôvodná) |
|---|---|---|---|
| Tlačidlo | zapína zariadenie a spúšťa počúvanie | tlačidlo A micro:bitu, kolík v tele vtáka | SW1 v batériovej vetve / prebudenie z hlbokého spánku |
| Mikrofón | sníma okolie | integrovaný MEMS mikrofón micro:bitu V2 | MAX9814 (analóg), neskôr INMP441 (I²S) |
| Mikrokontrolér | spracuje zvuk a rozhodne | Nordic nRF52833 (64 MHz Cortex-M4F, 128 kB RAM) | ESP32-S3 |
| Zvukový výstup | prehrá odpoveď | integrovaný reproduktor micro:bitu V2 | DFPlayer Pro, neskôr MAX98357A + 40 mm reproduktor |
| Napájanie | energia | batérie cez konektor micro:bitu / USB | LiPo 500 mAh + TP4056 + tepelná poistka |
| Telo | drží všetko pokope, je rozhraním | 3D tlač (1,2× skutočnej veľkosti), drevená edícia z CNC | dve polovice zo smrekového hranola |

## Model v Enterprise Architect

Architektúra je v modeli Enterprise Architect (balík *7D – Nightjar*, D4) v dvoch variantoch. Spoločné bloky:
tlačidlo, mikrofón, MCU, zosilňovač a napájanie.

![D4 – System Architecture, variant micro:bit v2](../../img/nightjar_7d_d4_architecture_microbit.png)

![D4 – System Architecture, variant ESP32-S3](../../img/nightjar_7d_d4_architecture_esp32s3.png)

## Tok spracovania

```mermaid
flowchart LR
  A["Snímanie okna zvuku<br/>16 kHz mono"] --> B["STFT<br/>FFT 512, posun 160"] --> C["64 log-Mel pásiem"] --> D["DS-CNN INT8<br/>P(pískanie)"] --> E{"Prah +<br/>N-okenný debounce"}
  E -- "pískanie" --> F["Prehratie odpovede"]
  E -- "nič" --> A
  F --> A
```

Podrobný rozpis riešenia je v [03-Solution Architecture](../03-solution-architecture/index.md), firmvér v
[06-Implementation](../06-implementation/index.md).

## Vyplnená šablóna 7Ds v Enterprise Architect

Export z balíka **PRJ-042 / NightJar** v triednom modeli Enterprise Architect (úplná šablóna 7Ds, D1–D7), vyplnený podľa dokumentácie projektu v decembri 2026. Všetky diagramy: [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/).

![D4 – Architektonické stavebné bloky (ABB)](../../img/ea/nightjar_ea_d4_abb.png)

*D4 – Architektonické stavebné bloky (ABB)*

![D4 – Stavebné bloky riešenia (SBB): súčiastky dosky v13 a prototyp micro:bit V2](../../img/ea/nightjar_ea_d4_sbb.png)

*D4 – Stavebné bloky riešenia (SBB): súčiastky dosky v13 a prototyp micro:bit V2*
