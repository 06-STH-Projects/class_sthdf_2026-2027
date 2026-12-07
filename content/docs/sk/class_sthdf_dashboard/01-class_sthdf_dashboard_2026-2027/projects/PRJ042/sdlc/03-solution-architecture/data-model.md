---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "d0f7bafa-21fd-49a0-bbaa-661159d6b2a2"
dao: "class_sthdf_dashboard"
title: "data model"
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

# Dátový model

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/datovy-model](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/datovy-model)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

V hardvérovom projekte je „dátový model“ súbor **rozmerov, súborov a parametrov**, na ktorých všetko ostatné stojí.
Všetky čísla krytu generuje `nightjar_v2.py` do `stl_v2/report_v2.json`.

## Rozmery vtáka a polotovaru

| Prvok | Rozmer (mm) | Poznámka |
|---|---|---|
| Hranol | 60 × 120 (hrúbka × šírka) | hobľovaný smrekový KVH Si, Hornbach |
| Polotovar na polovicu (X × Y × Z) | 333,3 × 120 × 60 | hranol narezaný na 333,3 mm |
| Vták zložený (d × š × v) | 313,2 × 113,3 × 99,9 | |
| Polovica (d × v × hrúbka) | 313,2 × 99,9 × 56,7 | |
| Prídavok v X a Y | 10 na každej strane | upnutie (obsluha CNC) |
| Drevo nad polovicou (Z) | 3,3 | 60 − 56,7 (obsluha CNC: 3) |
| Vnútorné rohy káps | R 4 | Ø 8 plochá fréza |
| Najtenšia stena | 6,4 (nabíjačka), 6,8 (mriežka) | ostatné kapsy 10,6 – 17,3 |
| Kolíky | 4 × Ø 8 × 30 buk, otvory Ø 8,2 × 15,5 v každej polovici | |

## Kapsy (od deliacej plochy, poloha v ráme vtáka)

| Kapsa | x od–do | z od–do | Hĺbka ľavá / pravá |
|---|---|---|---|
| Doska v13 (leží na 1,9 mm rímsach) | 131,8 – 230,2 | 38,7 – 55,3 | 14,4 / 14,4 |
| ESP32-S3 vývojová doska | 158,3 – 228,3 | 16,3 – 29,8 | 15,5 / 15,5 |
| TP4056 nabíjačka | 133,3 – 164,3 | 21,3 – 29,8 | 9,5 / 9,5 |
| USB kanál (ústi pod chvostom) | 117,3 – 139,3 | 19,4 – 28,4 | 6,5 / 6,5 |
| LiPo na hrane | 176,3 – 214,3 | 18,3 – 51,3 | – / 23,5 |
| Reproduktor Ø 40,6 | stred 197,3 | stred 34,3 | 41,4 / – |
| Mikrofón MAX9814 (cez šev) | 244,7 – 272,7 | 61,5 – 78,5 | 5,0 / 6,0 |
| Kanál driek tlačidla | 172,2 – 180,6 | 54,3 – chrbát | 4,2 / 4,2 |

Plus kanály pre vodiče, zárezy na páčenie na spodku, mriežka 19 × Ø 3,5 (hex raster 6 mm v okruhu R15 okolo stredu reproduktora) a otvor mikrofónu Ø 3 pozdĺž švíku pod zobákom. Celá tabuľka: `NIGHTJAR_V2_GUIDE.pdf`.

![Ľavá polovica – kapsy](../../img/inside_left_parts.png)

## Súbory projektu (repozitár ST-016-MOTHERBOARD)

| Cesta | Obsah |
|---|---|
| `enclosure/smvit-cnc-v2-correction.blend` | sochársky model (Blender) |
| `enclosure/nightjar_v2.py` | úprava modelu, kapsy, kontrola stien a kolízií, veľkosť podľa hranola |
| `enclosure/stl_v2/nightjar_v2_{left,right}_half.stl` | polovice v polohe na stroji (mm) |
| `enclosure/stl_v2/nightjar_v2_stock_{left,right}.stl` | polotovary 333,3 × 120 × 60 |
| `enclosure/stl_v2/nightjar_v2_button.stl` | hlavica tlačidla |
| `LELEK_board_v13.fzz`, `LELEK_board_v13L.fzz` | schéma, breadboard, PCB |
| `firmware/whistle/whistle.ino` | firmvér ESP32-S3 |
| `lelek_churr.wav` / `.mp3` | zvuk (6,0 s) |

## Zvuk v prehrávači
```
/lelek.mp3      ← 6 s vrčania, MP3; nahráva sa cez USB-C DFPlayera Pro (128 MB flash), bez článku
```
- DFPlayer Pro hrá súbor hneď po zapnutí; hlasový oznam pri štarte sa raz vypne príkazom `AT+PROMPT=OFF`.
- Firmvér nepoužíva sériovú linku – prehrávač riadi len pripojením zeme cez Q1.

## Parametre detektora pískania (`whistle.ino`)

| Parameter | Hodnota | Význam |
|---|---|---|
| `FS`, `N` | 8000 Hz, 256 | blok 32 ms |
| `KMIN`, `KMAX` | 29, 112 | Goertzelove pásma 906 – 3500 Hz |
| `TONAL` | 0,45 | podiel energie bloku v najsilnejšom tóne |
| `LEVEL` | 20 (≈ 15 mV) | pod tým je ticho |
| `HOLD` | 8 | tonálnych blokov za sebou = 256 ms |
| `DRIFT` | 6 pásiem (≈ 190 Hz) | dovolená zmena výšky medzi blokmi |
| `PLAY_MS` | 7000 ms | štart prehrávača + 6 s vrčania |
| `MIC_SETTLE_MS` | 200 ms | ustálenie mikrofónu po zapnutí |

**Navigation:** [⬆️ Solution Architecture](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
