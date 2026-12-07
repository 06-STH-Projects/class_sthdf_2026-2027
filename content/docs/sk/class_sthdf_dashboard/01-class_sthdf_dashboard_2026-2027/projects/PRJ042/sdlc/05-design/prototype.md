---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "000d7492-9358-4976-9a1c-6d4a3e67d0df"
dao: "class_sthdf_dashboard"
title: "prototype"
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
sidebar_position: 1
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Prototypy / dizajn

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/) · [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/navrhy-rozhrania](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/navrhy-rozhrania)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

## 03 Design

> **Stav 2026-10-15 – doska v13 / v13L, kryt Nightjar v2.** Princíp „nula v pokoji“ rieši tlačidlo v batériovej vetve; servis = rozobrateľné polovice na kolíkoch a nabíjanie cez micro-USB pod chvostom; rozmery dosky sú od v4 pevné (89,4 × 27,9 mm). Vývoj: [KNIFE blog](https://knifes.nightjar.gift/sk/knifes/).

Návrh architektúry, „dátového modelu“ (tu: rozmery, kapsy, súbory) a používateľského rozhrania
(tlačidlo, pískanie, mriežka, nabíjací port) projektu **LELEK**.

![Ľavá polovica s dielmi](../../img/inside_left_parts.png)


### Návrhové princípy
1. **Elektronika v strede hmoty** – kapsy sa frézujú zvnútra do oboch polovíc, vonkajší tvar zvonku; steny ≥ 6,4 mm.
2. **Veľkosť z hranola** – vták je taký veľký, aký sa zmestí do kúpiteľného hranola 60 × 120 mm s prídavkami 10 mm (X/Y) a 3 mm (Z).
3. **Nula v pokoji** – pustené tlačidlo odpojí všetko; ESP32-S3 navyše drží prehrávač vypnutý, kým nepočuje pískanie.
4. **Servis** – polovice na bukových kolíkoch lepených len do jednej polovice, nabíjanie cez micro-USB pod chvostom.
5. **Drevo je rozhranie** – drevená hlavica tlačidla na chrbte, mriežka a otvor mikrofónu vyvŕtané v dreve; žiadna elektronika navonok.
6. **Vrstvy bezpečnosti** – chránený článok, tepelná poistka 77 °C, nabíjanie 0,36 A, steny ≥ 6 mm; výstelka kapsy otvorená (CR-05). Podrobne v [7Ds → D4](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d4-navrh/).

## 🎨 UI Mockups

Rozhranie lelka sú **štyri fyzické prvky a jeden zvukový** – všetko ostatné je schované v dreve.

![Vrch – hlavica tlačidla](../../img/top.png)

### 1. Hlavica tlačidla na chrbte
- Kupola Ø 18 × 6 mm vyčnieva 1,5 mm nad chrbát, presne na švíku polovíc nad SW1.
- Štvorcový driek 8 × 8 mm (neotáča sa), golier 14 × 14 × 3 mm ju drží vnútri; celková výška 41,4 mm.
- Z dreva alebo 3D tlač (PLA, PETG, PVB, PC blend carbon fiber); `nightjar_v2_button.stl`.

### 2. Pískanie
- Drž tlačidlo, po ≈ 0,5 s zapískaj (aspoň ≈ 0,26 s tónu v pásme 0,9 – 3,5 kHz).
- Mikrofón je v hlave, otvor Ø 3 mm pod zobákom; počas vrčania je vypnutý.

### 3. Zvuková mriežka
- 19 otvorov Ø 3,5 mm v hex rastri 6 mm na ľavom boku, presne nad reproduktorom – z 1 m pôsobí ako kresba peria.

### 4. Nabíjací port a servis
- micro-USB nabíjačky TP4056 ústi pod chvostom; nabíja sa s pusteným tlačidlom.
- Dva zárezy na spodku na rozpáčenie polovíc pri servise (kolíky lepené len v jednej polovici).

![Spodok – USB pod chvostom a zárezy](../../img/bottom.png)

### Interakčný scenár
1. Vezmeš lelka do ruky a držíš tlačidlo na chrbte.
2. Zapískaš. Do ≈ 2 s sa ozve vrčanie lelka (6 s), potom znova počúva.
3. Pustíš tlačidlo – všetko je vypnuté.
4. Keď prestane reagovať, nabi ho cez micro-USB pod chvostom.

**Navigation:** [⬆️ Design](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
