---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "94de88fa-a0b7-409a-afb6-a93a77c94f09"
dao: "class_sthdf_dashboard"
title: "api reference"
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
sidebar_position: 5
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Referencia pre úpravy

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/dokumentacia/referencia-api](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/dokumentacia/referencia-api)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

Hardvérové „API“ lelka – všetko, čo potrebuješ na úpravu správania bez čítania celého firmvéru (`firmware/whistle/whistle.ino`).

## Piny ESP32-S3 (viď [schéma](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/diagram-architektury))

| Konštanta | Pin | Smer | Aktívna úroveň | Význam |
|---|---|---|---|---|
| `CTRL_PIN` | GPIO5 | out | HIGH | spína Q1 – prehrávač má zem a hrá |
| `MIC_PWR_PIN` | GPIO6 | out | HIGH | napájanie mikrofónu MAX9814; LOW počas hrania |
| `MIC_PIN` | GPIO4 | in (analog) | – | výstup mikrofónu (ADC1, 12 bit, útlm 11 dB) |

## Konštanty firmvéru

| Konštanta | Default | Efekt |
|---|---|---|
| `FS` | 8000 Hz | vzorkovanie |
| `N` | 256 | vzorky na blok (32 ms) |
| `KMIN`, `KMAX` | 29, 112 | Goertzelove pásma 906–3500 Hz |
| `TONAL` | 0.45 | prah tonality (0–1) |
| `LEVEL` | 20 | prah úrovne (≈ 15 mV RMS) |
| `HOLD` | 8 | tonálnych blokov za sebou = pískanie (256 ms) |
| `DRIFT` | 6 | dovolená zmena výšky medzi blokmi (≈ 190 Hz) |
| `PLAY_MS` | 7000 ms | ako dlho má prehrávač zem (štart ≈ 1 s + 6 s vrčania) |
| `MIC_SETTLE_MS` | 200 ms | ustálenie mikrofónu po zapnutí; tieto bloky sa zahodia |
| `LELEK_BOARD` | 13 | v13 / v13L |

## Prehrávač DFPlayer Pro

- Hrá `/lelek.mp3` hneď po zapnutí; firmvér ho ovláda len zemou cez Q1 (CTRL), sériovú linku nepoužíva.
- Jednorazové nastavenie cez AT príkazy (115200 Bd, RX/TX modulu, uloží sa): `AT+PROMPT=OFF` vypne hlasový oznam pri štarte; hlasitosť `AT+VOL=` podľa potreby.
- Zosilňovač L+ / L− cez R1 ∥ R2 (5 Ω; v13L 10 Ω) na reproduktor 8 Ω 0,5 W.

## Rozšírenia (nápady, viď [Improvement Log](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/udrzba/zaznam-zlepseni))
- **Iná citlivosť:** `TONAL` (vyššie = prísnejšie), `HOLD` (dlhšie pískanie), `LEVEL` (hlasnejšie pískanie).
- **CNN namiesto Goertzela:** [KNIFE-009](https://knifes.nightjar.gift/sk/knifes/knife-009/) – odolnosť voči stálemu tónu.
- **Senzor pohybu:** PIR namiesto mikrofónu pre náučný chodník.

**Navigation:** [⬆️ Operation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
