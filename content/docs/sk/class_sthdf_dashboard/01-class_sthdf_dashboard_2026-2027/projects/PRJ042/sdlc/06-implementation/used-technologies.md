---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "9e9eb8ea-e8c6-4808-9c75-21a5bbffc932"
dao: "class_sthdf_dashboard"
title: "used technologies"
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
sidebar_position: 8
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Použité technológie a kusovník

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/pouzite-technologie](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/pouzite-technologie)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

## Softvér a nástroje

| Oblasť | Nástroj | Prečo |
|---|---|---|
| Sochársky model | **Blender 5.x** | tvar lelka (perie, oko, zobák) sa ľahšie sochá ako modeluje parametricky |
| Úprava modelu pre CNC | **Python** (`nightjar_v2.py`: numpy, trimesh, manifold3d, scikit-image…) | hlava dopredu, bez nôh, symetria, bez podrezaní, kapsy, kontrola stien a kolízií, veľkosť podľa hranola |
| CAM | **Autodesk Fusion** (Manufacture, mesh ako model) | 2D adaptive na kapsy, 3D hrubovanie a dokončenie guľovou frézou |
| CNC | portálová fréza v dielni (pracovná plocha 2500 × 1250 × 150 mm) | obe polovice v dvoch upnutiach |
| Návrh dosky | **Fritzing 1.0.8** + Python generátory, ngspice | schéma, breadboard, PCB, kontrola spojov, simulácia všetkých stavov |
| Firmvér | **Arduino IDE 2.x + ESP32 core** (ESP32-S3) | Goertzelov detektor pískania, ovládanie Q1 a napájania mikrofónu |
| Zvuk | Audacity | strih 6 s, normalizácia, export MP3 |
| Meranie a stavba | multimeter, spájkovačka | napätia pred vložením článku, spoje dosky |
| Dokumentácia | Docusaurus + Vercel, SVG ilustrácie, Git | tento web |

## Kusovník – elektronika v13 (batéria)

*Interaktívne karty súčiastok sú v pôvodnej dokumentácii: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/pouzite-technologie](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/pouzite-technologie).*

## Kusovník – elektronika v13L (napájanie z USB)

*Interaktívne karty súčiastok sú v pôvodnej dokumentácii: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/pouzite-technologie](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/pouzite-technologie).*

Ceny z 3. a 12. 10. 2026, s DPH, bez poštovného. U3 (MCP1700) a C3 nepredáva techfun.sk ani LaskaKit – objednať u distribútora.

## Kusovník – drevo a materiál

| # | Položka | Špecifikácia | Ks | Kde kúpiť | Cena |
|---|---|---|---|---|---|
| 1 | Smrekový KVH hranol | **Si 60 × 120 mm, hobľovaný**, 2,5 m (3 vtáky) alebo 4 m (5 vtákov) | 1 | Hornbach 7886156 / 7886160 | 19,69 € / 31,36 € (≈ 6,56 € na vtáka) |
| 2 | Bukové kolíky | Ø 8 × 30 mm, drážkované | 4 | Hornbach, OBI | neoverené |
| 3 | Moridlo | červené, na drevo | 1 | Hornbach, OBI | neoverené |
| 4 | Vosk a lak | podľa odporúčania obsluhy CNC | 1 + 1 | Hornbach, OBI | neoverené |
| 5 | Sanding sealer | pred posledným prechodom a pred morením (vyrovná nasiakavosť smreka) | 1 | Hornbach, OBI | neoverené |
| 6 | Brúsny papier | P120, P180, P240 | po 2 | Hornbach | ≈ 3 € |
| 7 | Obojstranná penová páska, tavné lepidlo / silikón | LiPo do kapsy, okraj reproduktora | 1 + 1 | Hornbach, OBI | neoverené |
| 8 | Frézy (ak nie sú v dielni) | Ø 8 plochá (dosah ≥ 45 mm), Ø 3 guľová, Ø 8,2 a Ø 3,5 vrták | 1 sada | tme.sk, dielňa | podľa dielne |

## Bezpečnosť – otvorené položky

Tepelná poistka F1, ochrana článku a nabíjací prúd 0,36 A sú v kusovníku vyššie. Otvorené (CR-05, R12):

| Položka | Na čo | Kde kúpiť |
|---|---|---|
| sľuda 0,5 mm alebo keramický tesniaci papier 1 mm | nehorľavá výstelka kapsy článku a nabíjačky | gme.sk (sľuda), Hornbach / OBI (krbový papier) |
| kaptonová páska, silikónové vodiče 24–26 AWG | žiadny holý vodič a spoj v dreve | laskakit.cz, tme.sk |

## Zdroj zvuku
- [xeno-canto.org – Caprimulgus europaeus](https://xeno-canto.org/species/Caprimulgus-europaeus): vybrať nahrávku s licenciou **CC BY / BY-NC / BY-NC-SA**, kvalita A/B, bez vetra; zapísať **XC číslo, autora a licenciu** do `audio/LICENSE.txt` a do dokumentácie.

História kusovníka (v1 až v13, obchody a ceny jednotlivých verzií) je v [KNIFE blogu](https://knifes.nightjar.gift/sk/knifes/).

**Navigation:** [⬆️ Implementation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
