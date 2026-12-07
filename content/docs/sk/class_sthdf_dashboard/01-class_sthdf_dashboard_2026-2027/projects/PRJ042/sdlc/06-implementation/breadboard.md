---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "e1976205-7149-427c-8e22-223ecb34ab1f"
dao: "class_sthdf_dashboard"
title: "breadboard"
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

# Breadboard

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/nepajive-pole](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/nepajive-pole)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

Obrázok, podľa ktorého sa dá celý prototyp zostaviť bez čítania schémy: **60-stĺpcový breadboard** (rady A–E a F–J,
pod radom J lišta **+** a pod ňou **−**, každá v 5 skupinách po 10 dier, hore lišty nie sú), každá súčiastka na konkrétnom
stĺpci a rade. Mimo breadboardu sú článok s nabíjačkou, mikrofón MAX9814, vývojová doska ESP32-S3 a reproduktor.
Obrázky sú breadboard pohľady dosiek **v13** a **v13L** z Fritzingu (`LELEK_board_v13.fzz`, `LELEK_board_v13L.fzz`),
skontrolované skriptom voči schéme (12 / 12 spojov) a simulované v ngspice vo všetkých štyroch stavoch.

![Breadboard v13 (batéria)](../../img/v13_breadboard.png)

![Breadboard v13L (napájanie z USB)](../../img/v13L_breadboard.png)

> Vlastný breadboard (60 × 10, lišty len dole) je vo Fritzingu súčiastka vyrobená pre tento projekt a je uložená v oboch .fzz.
> **Over si lišty multimetrom** – niektoré breadboardy majú lištu v strede prerušenú (vtedy ju premosti krátkym drôtikom).

## Umiestnenie súčiastok (v13)

| Pásy | Súčiastka | Poznámka |
|---|---|---|
| 2–9 | F1 tepelná poistka 77 °C v rade H | + článku do J2, VBAT na lištu + z J9 |
| 6 | C1 470 µF | stojí v lištách: + noha v lište +, − noha v lište − |
| 11 / 16 | SW1 tlačidlo cez stredovú medzeru | dolné pásy = VBAT (z J11 na lištu +), horné pásy = VSW (spínané) |
| 21–23 | U3 MCP1700 v rade B | GND, VIN, VOUT; VSW z C16 do C22; GND z E21 na lištu − |
| 24 (dole) | pás 3,3 V | výstup U3 (F24), 3V3 vývojovej dosky (J24), C3 (I24) |
| 24–26 (dole) | C3 1 µF | I24 – I26, GND z J26 na lištu − |
| 28 (dole) | pás MICPWR | GPIO6 vývojovej dosky → VDD mikrofónu (napájanie mikrofónu z pinu) |
| 30 (dole) | pás MIC | výstup mikrofónu (OUT) → GPIO4 vývojovej dosky |
| 36–41 | U2 DFPlayer Pro | VIN … DACL v rade I, KEY … L+ v rade C; VSW do VIN (J36), GND (J37) na drain Q1 |
| 44–48 | R1 (rad A), R2 (rad B) | z L+ (B41 → D44) na + reproduktora (C48) |
| 54–56 | Q1 IRLB4030 v rade F | G, D, S; CTRL z GPIO5 na G54; source na lištu − |
| 54–58 | R5 100 kΩ v rade H | z pásu gate Q1 do pásu 58, potom na lištu − |

Lišta − berie všetky zeme: − článku, C1, U3 / C3, mikrofón, ESP32-S3, source Q1 a R5.

## v13L – rozdiely
- Bez článku, nabíjačky, F1, U3 a C3: VSW (5 V) ide z pinu 5V vývojovej dosky cez tlačidlo; na doske treba **spojiť prepojku IN-OUT**, inak pin 5V nedáva napätie.
- R1 / R2 v pásoch 44–48 a **R3 / R4** v pásoch 48–52 (rady C, D) – 10 Ω pri 5 V; + reproduktora na A52.
- **R6 680 Ω a R7 1 kΩ** v horných pásoch 16–24: delič zo spínaných 5 V na **EN** vývojovej dosky (pás 20), zem R7 na lištu −. Pustené tlačidlo = ESP32-S3 drží hardvér v resete.
- MICPWR v páse 24, MIC v páse 30.

## Postup zostavenia
1. Zasuň F1, C1, tlačidlo SW1, U3 a C3 (v13L: tlačidlo, R6, R7).
2. DFPlayer Pro, R1 / R2 (v13L aj R3 / R4), Q1 a R5.
3. Prepojky – najprv zeme na lištu −, potom VBAT / VSW, potom signály (CTRL, MIC, MICPWR).
4. Mimo breadboardu pripoj mikrofón (VDD na MICPWR, OUT na MIC, GND), ESP32-S3 (3V3, GND, GPIO4, GPIO5, GPIO6) a reproduktor.
5. **Pred článkom zmeraj multimetrom** polaritu a napätia (výstup nabíjačky, VSW pri stlačenom tlačidle, 3,3 V za U3). Článok pripoj ako posledný.
6. Drž tlačidlo, počkaj ≈ 0,5 s a zapískaj: ESP32-S3 vypne mikrofón, zapne Q1 a DFPlayer Pro zavrčí. Po pustení tlačidla je všetko bez napätia.

Zvuk sa do modulu nahráva raz cez jeho USB-C (`/lelek.mp3`), **s odpojeným článkom**. Nabíjať sa smie len cez micro-USB na TP4056.

## Rozdiel oproti finálnemu kusu
- Tlačidlo SW1 stláča na finálnom kuse drevená hlavica so štvorcovým driekom (viď [UI mockupy](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/navrhy-rozhrania)).
- Breadboard nahradí doska LELEK v13 (89,4 × 27,9 mm), ktorá leží na rímsach v kapse polovíc; ESP32-S3 je pod ňou.

## Súvisiace pohľady

![v13 schéma](../../img/v13_schematic.png)

![v13L schéma](../../img/v13L_schematic.png)

**Navigation:** [⬆️ Implementation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
