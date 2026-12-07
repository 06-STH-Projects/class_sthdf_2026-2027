---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "944baa2c-be2d-4e65-9b55-1edff9d531f2"
dao: "class_sthdf_dashboard"
title: "feasibility study"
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

# Štúdia uskutočniteľnosti

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/analyza/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/analyza/) · [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/analyza/studia-realizovatelnosti](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/analyza/studia-realizovatelnosti)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

## 02 Analysis

> **Stav 2026-10-15 – doska v13, kryt Nightjar v2.** Vývoj odpovedí (13 verzií dosky, 2 verzie krytu): [KNIFE blog](https://knifes.nightjar.gift/sk/knifes/).

Analýza uskutočniteľnosti, rizík a alternatív riešenia projektu **LELEK**.

### Kľúčové otázky, ktoré analýza zodpovedá
1. Aký zdroj zvládne zosilňovač aj mikrokontrolér? → **LiPo 503035 500 mAh** s ochranou, C1 470 µF na špičky. Pozri [prúdovú bilanciu](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/analyza/studia-realizovatelnosti#prúdová-bilancia).
2. Ktorý zvukový modul? → **DFPlayer Pro** – 128 MB flash, zosilňovač, hrá hneď po zapnutí (stačí mu spínať zem).
3. Ako dosiahnuť nulu v pokoji? → **Tlačidlo v batériovej vetve** pred všetkým ostatným.
4. Ako reagovať na pískanie bez ďalšieho čipu? → **ESP32-S3** s mikrofónom MAX9814 a Goertzelovým detektorom; prehrávač spína MOSFET Q1.
5. Aké drevo a aká veľkosť? → **Smrekový KVH hranol 60 × 120 mm** z Hornbachu; veľkosť vtáka určuje hranol (313 × 113 × 100 mm).


### Riziká identifikované v analýze
Pozri [7Ds → Risks](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d1-riadenie/rozhodnutia/rizika/) a [Impact Analysis](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/riadenie-zmien/analyza-dopadov).

## 📈 Feasibility Study

### Technická uskutočniteľnosť

#### Prúdová bilancia

| Časť | Odber | Zdroj údajov |
|---|---|---|
| Všetko s pusteným tlačidlom | len ochrana článku a TP4056 (µA) | architektúra – tlačidlo v batériovej vetve |
| ESP32-S3 pri počúvaní (240 MHz, Wi-Fi vypnuté) | ≈ 100 mA pri 3,3 V | odhad (KNIFE-009 / v10) |
| MAX9814 mikrofón | ≈ 3 mA | datasheet; napájaný z GPIO6 |
| U3 MCP1700 | max. 250 mA | datasheet – pokryje ESP32-S3 + mikrofón |
| DFPlayer Pro pri hraní | 20 – 110 mA | DFRobot („viac než 20 mA“), nezmerané |
| Max. prúd článku GeB 503035 | 0,25 A (0,5 C) | predajca → špičky zosilňovača kryje C1 470 µF |
| Zosilňovač do 8 Ω na plnom článku | ≈ 1 W (odhad) | reproduktor 0,5 W → R1 ∥ R2 = 5 Ω v sérii, ≤ 0,38 W, −4 dB |

**Záver:** pri držanom tlačidle berie ESP32-S3 + mikrofón ≈ 0,1 A, pri hraní spolu ≈ 0,2 – 0,25 A – na hrane článku, preto C1.
Gombíkové články ani AAA by zosilňovač a ESP32-S3 neutiahli.

#### Nabíjanie

| R_PROG na TP4056 | Prúd | Pre článok 500 mAh |
|---|---|---|
| 1,2 kΩ (z výroby) | 1 A (2 C) | príliš veľa |
| 2,4 kΩ | 0,5 A (1 C) | na hrane |
| **3,3 kΩ** | **0,36 A (0,7 C)** | ✅ zvolené, ≈ 0,5 W tepla, nabitie za 1,5 – 2 h |

#### Mikrokontrolér a detekcia pískania
- **ESP32-S3 N8R2** (techfun.sk, 9,65 €): ADC1 na GPIO1–10, dosť výkonu na Goertzelove filtre v reálnom čase a neskôr na malú CNN (KNIFE-009).
- Detektor: 8 kHz, bloky 32 ms, 906 – 3500 Hz, 8 tonálnych blokov za sebou; v Python modeli spoľahlivo rozozná pískanie aj tiché pískanie, ignoruje šum, reč, tlieskanie a samotné vrčanie. **Stály tón 2 kHz ho spustí.**
- MAX9814 má AGC – blízke aj vzdialené pískanie dáva podobnú úroveň.

#### Drevo a CNC

| Hranol (hrúbka × šírka) | Obchod | Vták | Verdikt |
|---|---|---|---|
| **KVH Si 60 × 120, smrek, hobľovaný** | **Hornbach 7886156 / 7886160** | **313 × 113 × 100** | ✅ zvolené |
| lepený SI 60 × 120 (glulam) | OBI 5101761 | 313 × 113 × 100 | lepené vrstvy budú vidieť |
| KVH Nsi 80 × 120 | OBI | 313 × 113 × 100 | o 20 mm hrubší, treba zrovnať |
| KVH Nsi 60 × 100 | OBI | 251 × 91 × 80 | ❌ zrezaný zadok zasiahne kapsu nabíjačky |
| 91 × 91 a menšie | obe | pod 75 výšky | ❌ elektronika sa nezmestí |

- OBI ani Hornbach nemajú hrubé tvrdé drevo (buk 20 × 20, dub 40 × 40) – smrek je na zozname drevín obsluhy CNC (lipa, javor, breza, smrek, borovica).
- Smrek sa trhá: ostré nástroje, krok 0,2 mm, sanding sealer.
- Pracovná plocha CNC v dielni 2500 × 1250 × 150 mm; polotovar 333,3 × 120 × 60 mm.

### Ekonomická uskutočniteľnosť
Odhad nákladov (podrobný kusovník v [Used Technologies](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/pouzite-technologie)):

| Skupina | Suma |
|---|---|
| Elektronika v13 (s ESP32-S3) | ≈ 35,77 € + U3 a C3 (≈ 1 €) |
| Drevo (1/3 hranola 2,5 m) | ≈ 6,56 € |
| Kolíky, moridlo, vosk, lak, brúsny papier | ≈ 10 – 15 € (neoverené) |
| **Spolu** | **≈ 55 – 60 €** |

### Organizačná uskutočniteľnosť
- 6–8 h týždenne od októbra do decembra ≈ 80–100 h – dostatočné pre frézovanie, elektroniku a dokumentáciu.
- Závislosti: rezervácia CNC (dve upnutia každej polovice), spájkovačka a multimeter, nákup hranola.

### Záver
Projekt je uskutočniteľný v rozsahu jedného semestra jednou osobou pri rozpočte do 70 €; otvorené ostáva zmerať skutočné odbery a časy na postavenom kuse.

**Navigation:** [⬆️ Analysis](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
