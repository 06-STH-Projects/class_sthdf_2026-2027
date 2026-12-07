---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "25dda421-376f-43b4-b2ef-505d07db03a5"
dao: "class_sthdf_dashboard"
title: "improvement log"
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

# Záznam zlepšení

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/udrzba/zaznam-zlepseni](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/udrzba/zaznam-zlepseni)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

| Dátum | Verzia | Vylepšenie | Dôvod | Stav |
|---|---|---|---|---|
| 2026-09-21 | docs | Založená dokumentácia projektu (7Ds, SDLC, Q12, KNIFE, ilustrácie) | štart projektu | ✅ |
| 2026-09-27 – 10-05 | hw-v1 – v7 | Zmenšenie dosky na 89,4 × 27,9 mm, kontrola Gerberov proti schéme, tlačidlo v napájaní, lacnejšie diely v medziach špecifikácie | tvar brucha, zásoby obchodov, cena ([KNIFE-003 – 006](https://knifes.nightjar.gift/sk/knifes/)) | ✅ |
| 2026-10-05 | hw-v8 | Tepelná poistka F1 77 °C v batériovej vetve | Li-ion v drevenom tele | ✅ |
| 2026-10-12 | hw-v9 / v10 | ESP32-S3 + mikrofón MAX9814: hrá len pri držanom tlačidle **a** pískaní | interakcia, žiadne náhodné spustenie | ✅ |
| 2026-10-12 | hw-v11 | Len nevyhnutné súčiastky (bez C2; v11L bez F1) | jednoduchosť | ✅ |
| 2026-10-12 | hw-v12 | Rozloženie na skutočnom 60-stĺpcovom breadboarde | stavba podľa obrázka | ✅ |
| 2026-10-12 | hw-v13 | Mikrofón napájaný z GPIO6, vypnutý počas hrania; v13L: tlačidlo drží ESP32-S3 v resete | vták nepočuje sám seba; všetko vypnuté po pustení | ✅ návrh, nepostavené |
| 2026-10-14 | kryt v2 | Nightjar v2 zo smrekového hranola 60 × 120, R4 rohy, kolíky, hlavica tlačidla na švíku | konzultácia s obsluhou CNC, dostupné drevo ([KNIFE-014](https://knifes.nightjar.gift/sk/knifes/knife-014/)) | ✅ návrh |
| 2026-10-15 | hw-v14 | Len súčiastky predávané na Slovensku / v Česku: modul LDO XC6220, poistka 84 °C (Hadex), MAX9814 z LaskaKitu | MCP1700 ani 77 °C poistka sa tu nedajú objednať ([KNIFE-015](https://knifes.nightjar.gift/sk/knifes/knife-015/)) | ✅ návrh, neobjednané |
| 2026-10-15 | hw-v15FULL | Zdieľanie záťaže (1N5819, NDP6020P, 470R) a tretí vodič z nabíjačky: USB sa dá kedykoľvek pripojiť aj odpojiť, článok zostáva pripojený a nabíja sa so správnym ukončením | vo v14 prúd dosky nedovolil TP4056 ukončiť nabíjanie ([KNIFE-016](https://knifes.nightjar.gift/sk/knifes/knife-016/)) | ✅ návrh + simulácia, nepostavené |
| 2026-10-16 | hw-v16FULL | Jedna hotová doska (Seeed XIAO ESP32-S3) s I2S zosilňovačom MAX98357A a I2S mikrofónom INMP441 nahrádza vývojovú dosku, nabíjačku, zdieľanie záťaže, regulátor, DFPlayer Pro a MAX9814 | menej dielov, asi 0,1-0,2 s od stlačenia po počúvanie, vrčanie do milisekúnd ([KNIFE-017](https://knifes.nightjar.gift/sk/knifes/knife-017/)) | ✅ návrh + simulácia, nepostavené |
| 2026-11-07 | hw-v18 / breadboard | Prvé hotové zapojenie na breadboarde: XIAO ESP32-S3 + MAX98357A + INMP441, tlačidlo budí ESP32-S3 z hlbokého spánku a zapína zosilňovač, vrčanie z milisekúnd | CNC po montáži komponentov do 3D vytlačenej varianty ([KNIFE-018](https://knifes.nightjar.gift/sk/knifes/knife-018/)) | ✅ hotové |
| 2026-11-25 | hw-microbit / 3D tlač | micro:bit V2 (mikrofón, reproduktor, batéria, USB a tlačidlo napájania na jednej doske) nahrádza breadboard s ESP32-S3; 3D tlač v 1,2× skutočnej veľkosti | logisticky lacnejšie ([KNIFE-019](https://knifes.nightjar.gift/sk/knifes/knife-019/), [KNIFE-020](https://knifes.nightjar.gift/sk/knifes/knife-020/), [KNIFE-021](https://knifes.nightjar.gift/sk/knifes/knife-021/)) | ✅ živé demo; frézovanie z dreva prebieha |
| 2026-10-15 | docs | KNIFE blog (príspevok na KNIFE), karty súčiastok, aktualizácia všetkých stránok na v13 | prehľadnosť | ✅ |
| – | hw-v13 | zmerať časy štartu, hlasitosť, nabíjací prúd a teplotu, odbery | hodnoty sú zatiaľ odhady a simulácie | 💡 backlog |
| – | hw | nehorľavá výstelka kapsy článku | CR-05, R12 | 💡 backlog |
| – | fw | CNN namiesto Goertzelovho detektora (odolná voči stálemu tónu) | KNIFE-009 | 💡 backlog |
| – | hw (nápad) | PIR senzor namiesto tlačidla pre náučný chodník | bez obsluhy | 💡 backlog |

**Navigation:** [⬆️ Operation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
