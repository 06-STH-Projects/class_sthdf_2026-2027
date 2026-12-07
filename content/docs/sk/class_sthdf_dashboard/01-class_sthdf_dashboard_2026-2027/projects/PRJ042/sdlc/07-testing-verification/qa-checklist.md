---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "8d4698d2-b6fa-47f4-9cd2-1eea090a62da"
dao: "class_sthdf_dashboard"
title: "qa checklist"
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

# QA checklist

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/testovanie/kontrolny-zoznam-qa](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/testovanie/kontrolny-zoznam-qa)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

## Pred každým frézovaním (bezpečnosť + kvalita)
- [ ] Ochranné okuliare, odsávanie, žiadne voľné oblečenie
- [ ] Polotovar pevne upnutý, skrutky / svorky **len v 10 mm okraji**, mimo dráhy nástroja
- [ ] Správny nástroj v klieštine, dotiahnutý; správna nula XY / Z (polotovar X −10, Y −10, Z 0)
- [ ] Simulácia dráh prebehla bez kolízie; prvý prejazd so zníženým posuvom
- [ ] Ruka na STOP tlačidle pri prvom zanorení
- [ ] Pri upnutí B: registračné kolíky sedia, deliaca plocha leží rovno

## Pred zatvorením polovíc
- [ ] Testy T-01, T-03, T-07 na doske v13 prešli a sú zapísané
- [ ] Napätia zmerané pred prvým pripojením článku (výstup nabíjačky, VSW, 3,3 V)
- [ ] R_PROG 3,3 kΩ na TP4056, nabíjanie overené (T-05)
- [ ] F1 v obvode, vývody ohnuté v predpísanej vzdialenosti (T-10)
- [ ] Všetky spoje v bužírke, silikónové vodiče, kapton pod doskou; vývody ≤ 3,5 mm
- [ ] Článok **s ochranou**, bez preliačin, na penovej páske; reproduktor prilepený okrajom
- [ ] Mikrofón kapsulou k deliacej ploche; otvor pod zobákom priechodný
- [ ] Hlavica tlačidla sa voľne pohybuje a stláča SW1
- [ ] Kolíky lepené **len do jednej polovice**; polovice sa zatvoria bez škáry

## Pred odovzdaním
- [ ] Všetky testy T-01 … T-11 vykonané a zapísané v [Test Results](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/testovanie/vysledky-testov)
- [ ] Moridlo, vosk a lak vytvrdnuté; mriežka a otvor mikrofónu priechodné
- [ ] Článok nabitý
- [ ] Nahrávka: XC číslo, autor, licencia v dokumentácii aj v `audio/LICENSE.txt`
- [ ] Repozitáre: model, STL, CAM, dosky, firmvér, fotky – všetko pushnuté; web nasadený
- [ ] Návod na použitie ([User Guide](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/dokumentacia/pouzivatelska-prirucka)) hotový

## Kód (firmvér)
- [ ] Kompiluje bez varovaní (ESP32S3 Dev Module, `LELEK_BOARD 13`)
- [ ] CTRL nastavený na LOW v `setup()` (R5 ho drží dovtedy)
- [ ] Mikrofón vypnutý pred zapnutím Q1 a zapnutý až po vypnutí Q1
- [ ] `whistle_sim.py` prejde na všetkých testovacích zvukoch

## Pred objednávkou dosky v13
- [ ] DRC vo Fritzing 1.0.8 a export Gerberov (zatiaľ neexportované)
- [ ] Rozmery ESP32-S3 dosky a výšky dielov zmerané a porovnané s kapsami
- [ ] Nehorľavá výstelka: rozhodnutie zapísané (CR-05, R12)

**Navigation:** [⬆️ Testing & Verification](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
