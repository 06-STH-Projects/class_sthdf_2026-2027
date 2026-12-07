---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "ee5815bf-dfa9-4bdb-af30-e6a68e0229e7"
dao: "class_sthdf_dashboard"
title: "06 implementation"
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
sidebar_position: 6
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# 06-Implementation

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

- [Odkazy na kód / repozitáre](./code-links.md)
- [Rozpoznávanie pískania pre micro:bit V2 (ML reťazec)](./whistle-detection.md)
- [Príprava micro:bitu V2 – nahranie a test firmvéru](./microbit-setup.md)
- [Zvukový hardvér – hľadanie chyby a prechod na micro:bit V2](./hardware-debugging.md)
- [Štruktúra kódu (firmvér `whistle.ino`, repozitáre)](./code-structure.md)
- [Breadboard – zapojenie v13 / v13L](./breadboard.md)
- [Postup výroby – elektronika, zvuk, CNC, montáž, dokončenie](./setup-instructions.md)
- [Použité technológie a kusovník](./used-technologies.md)

**Navigation:** [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)

## Hardvérové zapojenie

### Prvý prototyp: Seeed XIAO ESP32-S3

Mikrofón, zosilňovač a reproduktor na breadboarde, tlačidlo spúšťa počúvanie. Funguje, ale zháňanie dielov
ho predražuje a ručné spoje sú nespoľahlivé.

![Zostava s ESP32-S3](../../img/esp32-s3-dev-board.jpg)

<iframe
  src="https://www.youtube-nocookie.com/embed/6mqjNdsBB7U"
  width="100%"
  height="480"
  title="Prvé práce na vtákovi (ESP32)"
  loading="lazy"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowFullScreen
/>

[Pozrieť na YouTube: Prvé práce na vtákovi (ESP32)](https://www.youtube.com/watch?v=6mqjNdsBB7U)

### Aktuálny prototyp: BBC micro:bit V2

Mikrofón, reproduktor, USB aj konektor batérie sú na jednej doske, ktorá sa zasunie priamo do vytlačeného
tela. Ostatné súčasti micro:bitu ostávajú nevyužité.

![Zostava s micro:bitom V2](../../img/microbit.jpg)

<iframe
  src="https://www.youtube-nocookie.com/embed/BzwhceRgwt4"
  width="100%"
  height="480"
  title="Aktualizácia vtáka (micro:bit)"
  loading="lazy"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowFullScreen
/>

[Pozrieť na YouTube: Aktualizácia vtáka (micro:bit)](https://www.youtube.com/watch?v=BzwhceRgwt4)

## Nahratie firmvéru

1. Pripoj micro:bit k počítaču cez USB; zobrazí sa ako disk `MICROBIT`.
2. Skopíruj naň `firmware/build/NightJar_Microbit.hex`.
3. Po dokončení kopírovania sa micro:bit sám reštartuje.
4. Podrž tlačidlo **A** a zapískaj.

Podrobne: [Príprava micro:bitu V2](./microbit-setup.md).

## Reťazec rozpoznávania pískania

```mermaid
flowchart LR
  A["zvuk z mikrofónu"] --> B["16 kHz mono"] --> C["aktívne okno"] --> D["STFT"] --> E["64-pásmová<br/>log-Mel reprezentácia"] --> F["DS-CNN"] --> G["P(pískanie)"] --> H["prah"]
```

Model sa trénuje v PyTorchi na PC, kvantizuje na INT8 a exportuje do firmvéru spolu s konštantami vstupnej
časti. Vstupná časť bola prepísaná explicitne (Hannovo okno, banka Mel filtrov, STFT, dB, normalizácia), aby
sa presne tie isté konštanty dali preniesť do C++; rozdiel voči referencii v Librosa je ≈ 1,6 × 10⁻⁵.
Pred Mel vstupnú časť je pri tréningu vložená simulácia snímacieho reťazca micro:bitu V2.

![D5 – Firmware Processing Pipeline (Enterprise Architect)](../../img/nightjar_7d_d5_firmware_pipeline.png)

Podrobne: [Rozpoznávanie pískania pre micro:bit V2](./whistle-detection.md).

## Telo: 3D tlač

![Vytlačené telo vtáka](../../img/3d-print.jpg)

Model krytu generuje skript, ktorý upraví sochársky model z Blendera, vyreže kapsy pre elektroniku a
skontroluje hrúbku stien a kolízie. Vytlačené telo je 1,2× skutočnej veľkosti.

## Telo: drevená edícia na CNC

![Výrobný postup](../../img/cnc-workflow.svg)

Drevenú edíciu frézujú zamestnanci SmartLabu na CNC z vlastného dreva (hranoly z OBI / Hornbachu).
Povrchová úprava: lazúra Slovlux orech.

| | |
|---|---|
| ![Frézovanie drevenej edície](../../img/wood-carving.jpg) | ![CNC fréza v dielni](../../img/cnc_machine.jpg) |
| ![CNC frézy – detail](../../img/cnc_router_bits_closeup.jpg) | ![Polotovar a polovica vtáka](../../img/stock_drawing.png) |

Podrobný postup: [Postup výroby](./setup-instructions.md), kusovník a dodávatelia: [Použité technológie](./used-technologies.md).

## Vyplnená šablóna 7Ds v Enterprise Architect

Export z balíka **PRJ-042 / NightJar** v triednom modeli Enterprise Architect (úplná šablóna 7Ds, D1–D7), vyplnený podľa dokumentácie projektu v decembri 2026. Všetky diagramy: [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/).

![D5 – Fázy implementácie A–I](../../img/ea/nightjar_ea_d5_implementation.png)

*D5 – Fázy implementácie A–I*
