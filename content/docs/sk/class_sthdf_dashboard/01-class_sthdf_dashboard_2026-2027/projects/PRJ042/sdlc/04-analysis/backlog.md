---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "4f6d9ed5-5eb9-40f6-b1df-9b4e8ddadfc9"
dao: "class_sthdf_dashboard"
title: "backlog"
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

# Backlog a analýzy

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/poziadavky/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/poziadavky/) · [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/poziadavky/pouzivatelske-pribehy](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/poziadavky/pouzivatelske-pribehy) · [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/poziadavky/nefunkcne-poziadavky](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/poziadavky/nefunkcne-poziadavky)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

## 01 Requirements

> **Stav 2026-10-15.** Požiadavky zodpovedajú aktuálnemu návrhu (v13, Nightjar v2). Zmeny voči schválenému zadaniu (nabíjanie v tele namiesto výmeny článku, pískanie ako druhá podmienka, smrekový hranol namiesto bukových dosiek) sú v [Change Request](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/riadenie-zmien/poziadavka-na-zmenu).

Zachytenie potrieb, cieľov a očakávaní používateľov projektu **LELEK**.

### Business požiadavky (BR)

| ID | Požiadavka | Priorita |
|---|---|---|
| BR-1 | Drevený lelek lesný (313 × 113 × 100 mm) vyfrézovaný na CNC z dvoch kusov smrekového hranola 60 × 120 mm. | must |
| BR-2 | Keď držíš **drevenú hlavicu tlačidla** na chrbte a zapískaš, zahrá nahrávku vrčania lelka (6 s). | must |
| BR-3 | Batéria sa **nabíja v tele** cez micro-USB pod chvostom, bez rozoberania (CR-05). | must |
| BR-4 | Keď sa nepoužíva, **nič nie je pod napätím** (tlačidlo v batériovej vetve). | must |
| BR-5 | Elektronika nie je viditeľná; jediné cudzie prvky sú hlavica tlačidla, zvuková mriežka, otvor mikrofónu a USB port. | should |
| BR-6 | Polovice sa dajú **rozobrať na servis** (kolíky lepené len v jednej polovici). | should |
| BR-7 | Postup je zdokumentovaný tak, aby ho zopakoval iný študent (KNIFE). | must |
| BR-8 | Celkové náklady do 70 € (elektronika v13 ≈ 35,77 €, drevo ≈ 6,56 €). | should |


### Mimo rozsahu (out of scope)
- Viac zvukov / prepínanie nahrávok – jedna nahrávka.
- Neurónová sieť (CNN) namiesto ručne písaného detektora – backlog ([KNIFE-009](https://knifes.nightjar.gift/sk/knifes/knife-009/)).
- Bezdrôtové funkcie (Wi-Fi, Bluetooth ESP32-S3 sú vypnuté).

## 🧑‍🤝‍🧑 User Stories

| ID | As a … | I want … | so that … | Akceptačné kritérium |
|---|---|---|---|---|
| US-1 | majiteľ lelka | držať tlačidlo, zapískať a počuť spev lelka | som mohol ukázať návšteve zvuk, ktorý inak nepočuť | zvuk začne do 3 s od pískania, hrá celý (6 s), potom znova počúva |
| US-2 | majiteľ lelka | nabiť ho bez rozoberania | ma nemusel nosiť na servis | micro-USB pod chvostom, nabíjanie s pusteným tlačidlom |
| US-3 | majiteľ lelka | aby lelek nič „nežral“, keď nehrá | batéria vydržala čo najdlhšie | s pusteným tlačidlom nič nie je pod napätím (meranie) |
| US-4 | majiteľ lelka | aby nespieval sám od seba | ma neprekvapil pri rozhovore alebo hudbe | reč, tlieskanie a hudba bez pískania ho nespustia; bez drženého tlačidla nikdy |
| US-5 | majiteľ lelka | aby tlačidlo vyzeralo ako súčasť vtáka | nebol na ňom žiadny gadget | drevená hlavica na chrbte, na švíku polovíc |
| US-6 | ornitológ / učiteľ | aby nahrávka bola skutočný lelek lesný | exponát bol vecne správny | zdroj nahrávky (xeno-canto, XC číslo, autor, licencia) je uvedený v dokumentácii |
| US-7 | ďalší študent STHDF | zopakovať postup na inom vtákovi | som nemusel objavovať to isté | KNIFE + kusovník + firmvér + model + skript v repozitári |
| US-8 | vyučujúci | vidieť priebeh projektu | som mohol hodnotiť proces, nie len výsledok | KNIFE blog, fotky z každého kroku, evidencia práce v 7Ds |

## 🔧 Non-Functional Requirements (NFR)

| ID | Kategória | Požiadavka | Overenie |
|---|---|---|---|
| NFR-1 | Pokojový stav | S pusteným tlačidlom nie je nič pod napätím; článok vybíja len jeho ochrana a TP4056 (µA). | multimeter za tlačidlom, test T-03 |
| NFR-2 | Výdrž | Aspoň **300 prehraní** na jedno nabitie článku 500 mAh. | odhad: 7 s × ≈ 0,25 A + počúvanie ≈ 0,5–0,7 mAh / prehranie → ≈ 700; overiť vzorkou 50 prehraní |
| NFR-3 | Zvuk | Počuteľné v tichej miestnosti na 5 m; bez viditeľného skreslenia. | subjektívny test 3 osoby, test T-01 |
| NFR-4 | Odozva | Zvuk začne do **3 s** od pískania (odhad od stlačenia ≈ 1,8 s). | stopky, test T-02 |
| NFR-4b | Spoľahlivosť | Reč, tlieskanie, hudba bez pískania ani vlastné vrčanie lelka ho nespustia. | test T-07 |
| NFR-5 | Mechanika | Stena dreva nad elektronikou min. **6 mm** (návrh: 6,4 mm); šev nerušivý z 1 m. | `report_v2.json`, vizuálna kontrola |
| NFR-6 | Mechanika | Polovice drží pokope trenie kolíkov; rozoberú sa páčením v zárezoch bez poškodenia. | test T-04 |
| NFR-7 | Bezpečnosť | Li-ion článok **s ochranou**, **tepelná poistka 77 °C** (F1), nabíjací prúd **0,36 A**; nabíjanie len s pusteným tlačidlom. | kontrola kusovníka, test T-05 |
| NFR-7b | Požiarna bezpečnosť | Silikónové vodiče, spoje v bužírke, doska pod kaptonom; drevo sa nedotýka holého vodiča. Nehorľavá výstelka kapsy článku – otvorené (CR-05, R12). | vizuálna kontrola + meranie izolácie, test T-10 |
| NFR-8 | Bezpečnosť dielne | CNC práca len s ochrannými okuliarmi, odsávaním a upnutým materiálom (skrutky / svorky len v 10 mm okraji). | checklist pred každým frézovaním |
| NFR-9 | Údržba | Nahrávka sa dá vymeniť cez USB-C prehrávača po rozobratí polovíc; firmvér cez USB-C ESP32-S3. | test T-06 |
| NFR-10 | Prostredie | Interiér, 15–30 °C; povrch moridlo + vosk + lak. | – |
| NFR-11 | Licencie | Nahrávka s licenciou CC (BY / BY-NC / BY-NC-SA) s uvedením autora. | dokumentácia |

**Navigation:** [⬆️ Analysis](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
