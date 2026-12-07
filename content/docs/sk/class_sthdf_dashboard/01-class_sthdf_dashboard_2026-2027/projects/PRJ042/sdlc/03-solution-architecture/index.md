---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "4d8aed8b-d9ae-4023-abac-2e0b52cd4281"
dao: "class_sthdf_dashboard"
title: "03 solution architecture"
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

# 03-Solution Architecture

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

- [Solution design – bloková schéma, schéma zapojenia a stavový automat (doska v13)](./design.md)
- [Dátový model – rozmery, kapsy, súbory, parametre detektora](./data-model.md)

**Navigation:** [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)

K tej istej funkcii vedú dve riešenia. Projekt začal modulárnou zostavou s ESP32-S3 a skončil pri
jednodoskovom micro:bite V2.

## Porovnanie variantov

| | ESP32-S3 (modulárny) | micro:bit V2 (jednodoskový) |
|---|---|---|
| Výpočtová jednotka | Seeed XIAO ESP32-S3 | Nordic nRF52833, 64 MHz Cortex-M4F |
| Pamäť | 8 MB flash | 512 kB flash, 128 kB RAM |
| Mikrofón | INMP441 cez I²S | integrovaný analógový MEMS |
| Zvukový výstup | MAX98357A cez I²S + reproduktor 40 mm | integrovaný reproduktor |
| Počet modulov a ručných spojov | veľa – dve I²S rozhrania, breadboard | jedna doska |
| Cena elektroniky | ≈ 25 € | ≈ 19 € |
| Stav | rozpoznal skutočné pískanie, potom zlyhalo snímanie mikrofónu | firmvér beží, živá ukážka v prezentácii |

![Zostava s vývojovou doskou ESP32-S3](../../presentation/img/slide-06-esp.jpg)

![Zostava s micro:bitom V2](../../presentation/img/slide-07-mb.jpg)

## Prečo micro:bit V2

Modulárny prototyp rozpoznal skutočné pískanie, takže reťazec spracovania signálu a strojového učenia funguje.
Mikrofón INMP441 však postupne prestal dodávať dáta: minimálny surový I²S test vrátil 0 z 512 nenulových
vzoriek aj po prepojení, prispájkovaní a oprave nesprávneho rezistora. Izolácia chyby vylúčila riadiacu
jednotku aj ML reťazec a zúžila problém na subsystém snímania. Širším problémom bol samotný modulárny reťazec –
každý ručný spoj je miestom možnej poruchy. Podrobne: [hľadanie chyby a prechod na micro:bit](../06-implementation/hardware-debugging.md).

## Softvérová architektúra (micro:bit V2)

```mermaid
flowchart TB
  subgraph FW["Firmvér NightJar_Microbit.hex (CODAL, C++)"]
    CAP["microphone_capture<br/>okno 1,25 s, 16 kHz"]
    FE["audio_frontend<br/>Hann, STFT, 64 Mel, dB, normalizácia"]
    RT["model_runtime<br/>DS-CNN INT8"]
    DEC["rozhodovanie<br/>prah + debounce"]
    OUT["odpoveď<br/>reproduktor"]
    ST["boot self-test<br/>golden vektory"]
  end
  subgraph PC["Vývoj na PC (Python, PyTorch)"]
    DS["MLEnd Hums & Whistles<br/>1 064 nahrávok, 37 interpretov"]
    TR["tréning DS-CNN V4<br/>46,9 k parametrov"]
    Q["INT8 kvantizácia a export"]
  end
  DS --> TR --> Q -- "model + konštanty frontendu" --> RT
  CAP --> FE --> RT --> DEC --> OUT
  ST -.-> RT
```

![D5 – Firmware Processing Pipeline (Enterprise Architect)](../../img/nightjar_7d_d5_firmware_pipeline.png)

## Mechanická architektúra

| Edícia | Výroba | Stav |
|---|---|---|
| Plastová | 3D tlač, telo 1,2× skutočnej veľkosti; otvor na USB, kolík tlačidla napájania, otvory na reproduktor a mikrofón | vytlačené |
| Drevená | CNC z hranola, dve polovice s kapsami pre elektroniku, bukové kolíky, moridlo + vosk + lak | frézuje SmartLab |

![Pravá polovica s dielmi](../../img/inside_right_parts.png)

## Pôvodná elektronika (doska v13)

Návrh vlastnej dosky s LiPo článkom, nabíjačkou TP4056, tepelnou poistkou, ESP32-S3, mikrofónom MAX9814 a
prehrávačom DFPlayer Pro je zdokumentovaný v [Solution design](./design.md). Ostáva ako referencia pre drevenú
edíciu s nabíjaním v tele.

![Architektúra v13](../../img/architecture-v13.svg)

## Vyplnená šablóna 7Ds v Enterprise Architect

Export z balíka **PRJ-042 / NightJar** v triednom modeli Enterprise Architect (úplná šablóna 7Ds, D1–D7), vyplnený podľa dokumentácie projektu v decembri 2026. Všetky diagramy: [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/).

![D4 – Stavový automat firmvéru (whistle.ino)](../../img/ea/nightjar_ea_d4_firmware_states.png)

*D4 – Stavový automat firmvéru (whistle.ino)*
