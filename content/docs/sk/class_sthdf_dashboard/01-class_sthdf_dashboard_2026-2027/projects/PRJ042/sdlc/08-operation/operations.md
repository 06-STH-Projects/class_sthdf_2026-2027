---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "79966f74-d562-4673-80d7-11c36c51e57b"
dao: "class_sthdf_dashboard"
title: "operations"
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

# Prevádzka a podpora

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/dokumentacia/pouzivatelska-prirucka](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/dokumentacia/pouzivatelska-prirucka)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

## Čo máš v ruke
Drevený **lelek lesný** (*Caprimulgus europaeus*) zo smreka. Vnútri má reproduktor, malý prehrávač, mikrofón
a mikropočítač, ktorý počúva. Keď držíš drevené tlačidlo na chrbte a zapískaš, zahrá nahrávku skutočného lelka –
„vrčanie“, ktoré počuť za teplých letných nocí na okrajoch borovicových lesov. Lelek je nočný vták a cez deň sedí
nehybne pozdĺž konára – presne tak, ako tento.

![Lelek](../../img/iso_front_left.png)

## Používanie
1. Stlač a **drž** drevenú hlavicu na chrbte.
2. Po pol sekunde **zapískaj** (stačí krátky tón, ≈ pol sekundy). Do ≈ 2 sekúnd sa ozve vrčanie (6 s).
3. Kým držíš tlačidlo, lelek po dohraní znova počúva – zapískaj ešte raz.
4. Pusť tlačidlo – lelek je úplne vypnutý a nič neodoberá.

Lelek nereaguje na reč, tlieskanie ani hudbu. Výnimka: stály pípajúci tón (rúra, telefón) ho môže spustiť.

## Nabíjanie
1. Pusti tlačidlo.
2. Zapoj micro-USB kábel do portu **pod chvostom** (z bežnej USB nabíjačky alebo počítača).
3. Nabíjanie trvá 1,5–2 hodiny; svetielko na nabíjačke vnútri prezradí koniec (cez port je slabo vidieť).

Jedno nabitie vydrží stovky prehraní.

### Bezpečnosť batérie – prosím, dodrž
- Nabíjaj na nehorľavom podklade, nie bez dozoru, a len s **pusteným** tlačidlom.
- Lelek nenechávaj na priamom slnku, na radiátore ani v aute.
- Ak by bol lelek teplý alebo cítiť zápach – odpoj nabíjanie, polož ho na kameň / dlažbu a ozvi sa.

Vnútri je článok s vlastným ochranným obvodom a tepelnou poistkou 77 °C, nabíjací prúd je obmedzený na 0,36 A.

## Výmena nahrávky (servis)
1. Opatrne rozpáč polovice v dvoch zárezoch na spodku (kolíky sú lepené len v jednej polovici).
2. Odpoj článok.
3. Pripoj prehrávač (DFPlayer Pro) cez jeho USB-C k počítaču a nahraď súbor `/lelek.mp3` iným MP3 (odporúčam 5–8 s).
4. Pripoj článok a zatvor polovice na kolíky.

## Starostlivosť o drevo
- Utieraj suchou handrou. Neumývaj vodou.
- Raz za rok–dva jemne prebrús P320 a obnov vosk.
- Mriežku a otvor mikrofónu pod zobákom čisti mäkkým štetcom.

## FAQ
- **Nereaguje vôbec.** Článok je vybitý – nabi ho. Ak nepomôže, mohla sa po prehriatí prerušiť tepelná poistka – servisný zásah, ozvi sa.
- **Počuje, ale nehrá.** Drž tlačidlo celý čas, kým hrá – pustením sa zvuk okamžite zastaví.
- **Nereaguje na pískanie.** Počkaj po stlačení pol sekundy, pískaj bližšie k hlave (mikrofón je pod zobákom), skús vyšší tón.
- **Spustil sa sám.** Len ak držíš tlačidlo a v miestnosti piští stály tón (rúra, telefón).
- **Hrá potichu / chrčí.** Článok je takmer vybitý, alebo je mriežka zanesená prachom.
- **Odkiaľ je nahrávka?** Z databázy xeno-canto (číslo XC…, autor …, licencia CC …) – uvedené v dokumentácii projektu.

**Navigation:** [⬆️ Operation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
