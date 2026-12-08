---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "e1265512-0c52-4b03-a562-a46fdf317844"
dao: "class_sthdf_dashboard"
title: "08 operation"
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
sidebar_position: 8
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# 08-Operation

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

- [Prevádzka a podpora – používateľská príručka](./operations.md)
- [Údržba](./maintenance.md)
- [Záznam zlepšení](./improvement-log.md)
- [Postup vydania](./release-procedure.md)
- [Referencia pre úpravy (piny, detektor, prehrávač)](./api-reference.md)

**Navigation:** [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)

## Ako sa Nightjar používa

1. **Podrž tlačidlo** – vták počúva.
2. **Zapískaj** smerom k vtákovi.
3. **Vták odpovie.** Kým držíš tlačidlo, po krátkej pauze počúva znova.
4. **Pusti tlačidlo** – vták stíchne a nič neodoberá.

```mermaid
flowchart LR
  I["nečinnosť"] -- "držať tlačidlo" --> L["počúvanie"] -- "pískanie rozpoznané" --> R["vták odpovie"] --> P["pauza"]
  P -- "tlačidlo stále držané" --> L
  L -- "pustiť tlačidlo" --> I
```

## Prevádzka a podpora

| Úkon | Kedy | Ako |
|---|---|---|
| Napájanie | keď prestane reagovať | výmena batérií, prípadne napájanie cez USB |
| Aktualizácia firmvéru | po zmene modelu alebo správania | skopírovať `NightJar_Microbit.hex` na disk `MICROBIT` |
| Zmena odpovede vtáka | podľa potreby | nový zvuk vo firmvéri; do budúcna knižnica druhov |
| Čistenie otvorov reproduktora a mikrofónu | podľa potreby | jemný štetec |
| Obnova povrchu drevenej edície | raz za 1–2 roky | jemný brúsny papier, vosk |

Ak sa po nahraní firmvéru objaví na disku `MICROBIT` súbor `FAIL.TXT`, nahranie zlyhalo a dôvod je v ňom.

## Prostredia

| Prostredie | Čo to je | Stav |
|---|---|---|
| DEV | breadboard s ESP32-S3, neskôr samotný micro:bit V2 | hotové |
| STAGE | micro:bit V2 vo vytlačenom tele | živá ukážka v prezentácii |
| PROD | drevená edícia, namorená a nalakovaná | frézuje SmartLab |
| DOCS | [knifes.nightjar.gift](https://knifes.nightjar.gift), [slides.nightjar.gift](https://slides.nightjar.gift), [nightjar.gift](https://nightjar.gift) | beží |

## Od prototypu k produktu

![Ideálny darček pre milovníkov vtákov](../../presentation/img/slide-14-end.jpg)

| Krok | Obsah |
|---|---|
| Slovenský štart | plastová edícia 39,90 €, drevená 69,90 €; cieľ 0,1 – 1 % slovenských pozorovateľov vtákov |
| Knižnica zvukov | 1 000+ druhov s licencovanými nahrávkami |
| Expanzia do Európy | Nemecko, Holandsko, Švédsko, Taliansko, Španielsko |
| Sériová výroba | výrobný náklad ≈ 20 € na kus v oboch edíciách |

Príručky pre pôvodnú dosku v13 (nabíjanie cez micro-USB pod chvostom, výmena nahrávky) sú v
[Prevádzka a podpora](./operations.md) a [Údržba](./maintenance.md).
