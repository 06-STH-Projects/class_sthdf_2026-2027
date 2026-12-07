---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "c0c595f6-678a-4bbf-8ba5-1cba39922a01"
dao: "class_sthdf_dashboard"
title: "change request"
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

# Change requesty

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/riadenie-zmien/poziadavka-na-zmenu](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/riadenie-zmien/poziadavka-na-zmenu)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

Schválené zadanie (21. 9. 2026): lelek z dvoch zlepených bukových dosiek, MP3 modul spínaný mikrokontrolérom, vymeniteľný článok za poklopom na bruchu, tlačidlo na kábli. CR nižšie vedú k aktuálnemu stavu (doska v13, kryt Nightjar v2).

## CR-01 – Nabíjateľný LiPo nabíjaný v tele (namiesto výmeny článku poklopom)
- **Zmena:** LiPo GeB 503035 500 mAh s ochranou + nabíjačka TP4056 s micro-USB portom pod chvostom.
- **Dôvod:** obchody nemali pôvodne zvolené články; poklop by oslabil telo a magnetické zatváranie by sa v smreku ťažko lícovalo.
- **Dopad:** kapsa LiPo v pravej polovici, kapsa nabíjačky a USB kanál v zadku; nabíjanie v dreve → CR-02.
- **Stav:** ✅ zavedené (v4+).

## CR-02 – Požiarna bezpečnosť
- **Zmena:** tepelná poistka F1 77 °C v batériovej vetve (v8), nabíjací prúd 0,36 A (R_PROG 3,3 kΩ), chránený článok, nabíjanie len s pusteným tlačidlom, steny ≥ 6,4 mm.
- **Otvorené:** nehorľavá výstelka kapsy článku a nabíjačky (sľuda / keramický papier) – rozhodnúť pred CNC (R12).
- **Stav:** ✅ v návrhu, ⚠️ výstelka otvorená.

## CR-03 – Mriežka z vnútra (upnutie A)
- **Zmena:** 19 otvorov Ø 3,5 mm sa vŕta z dna kapsy reproduktora pri upnutí A (≈ 10 mm) a otvorí sa pri frézovaní vonkajšku (upnutie B).
- **Dôvod:** otvory sú kolmé na reproduktor a nemusí sa nulovať na zakrivenom povrchu.
- **Stav:** ✅ v návrhu krytu v2.

## CR-04 – Tlačidlo v napájaní namiesto spánkového režimu
- **Zmena:** tlačidlo SW1 v batériovej vetve pred všetkým ostatným; pustené = nič nie je pod napätím.
- **Dôvod:** nula v pokoji architektúrou, nie firmvérom; menej súčiastok.
- **Stav:** ✅ (v6+), zachované aj s ESP32-S3.

## CR-05 – Lacnejšie diely bez straty kvality
- **Zmena:** techfun.sk + LaskaKit; kompenzácie: R1 ∥ R2 = 5 Ω pred 0,5 W reproduktorom, R_PROG 3,3 kΩ, C1 470 µF na prúdové špičky.
- **Stav:** ✅ (v7+).

## CR-06 – Pískanie ako druhá podmienka
- **Zmena:** ESP32-S3 N8R2 + mikrofón MAX9814 + MOSFET Q1 v zemi prehrávača; hrá len pri držanom tlačidle **a** rozpoznanom pískaní.
- **Dopad:** +≈ 18 € (ESP32-S3 9,65 €, mikrofón 5,50 €, Q1 1,95 €, U3, C3, R5); kapsy pre vývojovú dosku a mikrofón; firmvér `whistle.ino`.
- **Stav:** ✅ v návrhu (v9–v13), firmvér neskompilovaný.

## CR-07 – Mikrofón vypnutý počas hrania, všetko vypnuté po pustení
- **Zmena:** mikrofón napájaný z GPIO6 (v13); v13L: delič R6 / R7 drží ESP32-S3 v resete pri pustenom tlačidle.
- **Stav:** ✅ v návrhu, simulované (12 / 12 spojov, ngspice).

## CR-08 – Drevo a kryt v2
- **Zmena:** namiesto zlepených bukových dosiek **hobľovaný smrekový KVH hranol 60 × 120 mm** (Hornbach); vták 313 × 113 × 100 mm, polotovar 333,3 × 120 × 60 mm, prídavky 10 mm (X/Y) a 3 mm (Z), vnútorné rohy R4; polovice spojené 4 bukovými kolíkmi (lepené len do jednej) namiesto lepenia; moridlo + vosk + lak namiesto oleja.
- **Dôvod:** OBI ani Hornbach nemajú hrubé tvrdé drevo; rady obsluhy CNC ([KNIFE-014](https://knifes.nightjar.gift/sk/knifes/knife-014/)).
- **Stav:** ✅ v návrhu (2026-10-14).

## CR-09 – Tlačidlo na chrbte namiesto tlačidla na kábli
- **Zmena:** drevená (alebo 3D tlačená) hlavica Ø 18 mm na chrbte, presne na švíku nad SW1; štvorcový driek a golier ju držia vo vnútri.
- **Dôvod:** jeden kus bez kábla a konektora; tlačidlo je zároveň hlavný vypínač.
- **Stav:** ✅ v návrhu krytu v2.

## Šablóna pre ďalšie CR
- **CR-NN – Názov**
- Pôvodný stav · Navrhovaná zmena · Dôvod · Dopad (rozsah/čas/náklady/riziko) · Priorita · Rozhodnutie · Dátum

**Navigation:** [⬆️ Change Management](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
