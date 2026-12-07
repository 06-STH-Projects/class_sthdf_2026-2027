---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "8afc45d0-ce50-4eb1-ab63-14c086b6377d"
dao: "class_sthdf_dashboard"
title: "sdlc"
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

# SDLC – Delivery Flow

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

Kostrová navigácia cez etapy SDLC projektu **Nightjar**.

- [01-Business](./01-business/index.md) – prečo, pre koho, trh, SWOT, ziskovosť
- [02-Top Level Architecture](./02-top-level-architecture/index.md) – bloky systému a ich väzby
- [03-Solution Architecture](./03-solution-architecture/index.md) – varianty ESP32-S3 a micro:bit V2, schémy
- [04-Analysis](./04-analysis/index.md) – požiadavky, uskutočniteľnosť, riziká, bezpečnosť
- [05-Design](./05-design/index.md) – telo vtáka, vývoj dosky, firmvér, rozhranie
- [06-Implementation](./06-implementation/index.md) – firmvér, ML reťazec, 3D tlač, CNC, kusovník
- [07-Testing & Verification](./07-testing-verification/index.md) – testy, QA, výsledky
- [08-Operation](./08-operation/index.md) – používanie, údržba, vydanie
- [09-Change Management](./09-Change-Management/index.md) – zmeny, dopady, poučenia

```mermaid
flowchart LR
  B["01 Business"] --> T["02 Top Level<br/>Architecture"] --> S["03 Solution<br/>Architecture"] --> A["04 Analysis"] --> D["05 Design"]
  D --> I["06 Implementation"] --> V["07 Testing &<br/>Verification"] --> O["08 Operation"]
  C["09 Change Management"] -.-> B
  C -.-> S
  C -.-> D
  C -.-> I
  V -. "overuje" .-> A
  O -. "validuje" .-> B
```

## Ako sa etapy viažu na 7Ds

Dokumentácia projektu je vedená v rámci **7Ds** a namodelovaná v Enterprise Architect (balík *7D – Nightjar*).
Tabuľka ukazuje, odkiaľ sa obsah jednotlivých etáp berie.

| Etapa SDLC | Disciplína 7Ds | Diagram v Enterprise Architect |
|---|---|---|
| 01 Business | D1 Management (ciele, SWOT), D2 Motivation, D3 Analysis (trh) | D1 – Goals & Success Criteria, D2 – Stakeholder Map, D3 – Problem & Context |
| 02–03 Architecture | D4 Design | D4 – System Architecture (ESP32-S3, micro:bit v2) |
| 04 Analysis | D3 Analysis, D1 Decisions (riziká) | D3 – Problem & Context |
| 05 Design | D4 Design | D4 – System Architecture |
| 06 Implementation | D5 Implementation | D5 – Firmware Processing Pipeline |
| 07 Testing & Verification | D6 Verification & Testing | D6 – Verification & Testing |
| 08 Operation | D5, D7 (HowTo) | – |
| 09 Change Management | D7 Lessons Learned | D7 – Lessons Learned |

![Balík 7D – Nightjar v Enterprise Architect](../img/nightjar_7d_model_tree.png)

Úplná dokumentácia: [knifes.nightjar.gift](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/) ·
[7Ds](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/) ·
[KNIFE-022 – 7D v Enterprise Architect](https://knifes.nightjar.gift/sk/knifes/knife-022/)

**Navigation:** [⬅️ Projekt](../index.md)
