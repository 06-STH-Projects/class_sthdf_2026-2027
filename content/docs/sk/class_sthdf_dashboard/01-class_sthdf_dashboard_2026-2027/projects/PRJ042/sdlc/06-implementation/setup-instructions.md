---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "7a473b89-eaac-4ff9-b3fb-917299d5df3d"
dao: "class_sthdf_dashboard"
title: "setup instructions"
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
sidebar_position: 7
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Postup výroby

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/navod-na-instalaciu](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/navod-na-instalaciu)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

Kompletný postup **od dielov po hotového lelka** (doska v13, kryt Nightjar v2). Každý krok má kontrolný bod (✅) – bez neho nepokračuj.
Podrobné rozmery a súradnice krytu sú v `enclosure/NIGHTJAR_V2_GUIDE.pdf`.

## Fáza A – Elektronika na breadboarde (míľnik M3)

**Potrebuješ:** diely z [kusovníka](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/pouzite-technologie), 60-stĺpcový breadboard, multimeter, spájkovačku, USB-C kábel.

1. **Priprav zvuk.** Nahrávku z xeno-canto zostrihaj na 6 s, normalizuj, ulož ako `lelek.mp3`. Pripoj DFPlayer Pro cez jeho USB-C (**bez článku**) a skopíruj súbor do koreňa (`/lelek.mp3`).
   ✅ Modul po pripojení k napájaniu sám zahrá súbor.
2. **Nahraj firmvér do ESP32-S3** podľa [Code Structure](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/struktura-kodu) (`LELEK_BOARD 13`).
   ✅ Sériový monitor (115200 Bd) beží, pri pískaní do mikrofónu vypíše `whistle at … Hz`.
3. **Zapoj obvod** podľa [breadboard rozloženia](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/nepajive-pole) alebo [schémy](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/navrh/diagram-architektury).
   ✅ Dvakrát skontroluj polaritu článku, C1 a orientáciu Q1 (G–D–S).
4. **Zmeraj napätia pred článkom** (z laboratórneho zdroja 3,7 V alebo z nabitého článku cez poistku): VSW pri stlačenom tlačidle ≈ 3,7 V, za U3 3,3 V, MICPWR 3,2 V pri počúvaní.
5. **Prvý test.** Drž tlačidlo, počkaj ≈ 0,5 s, zapískaj. Do ≈ 2 s má zaznieť vrčanie (6 s), potom ticho a počúvanie znova.
   ❌ Nehrá? → [Troubleshooting](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/riesenie-problemov/).
6. **Test falošného spustenia:** reč, tlieskanie, hudba bez pískania → nič. (Stály tón 2 kHz spustí – známe obmedzenie.)
7. **Test pustenia:** počas vrčania pusti tlačidlo → zvuk okamžite zmĺkne; multimetrom over, že za tlačidlom nie je napätie.

![Breadboard v13](../../img/v13_breadboard.png)

## Fáza B – Doska v13

1. Osaď dosku LELEK v13 (89,4 × 27,9 mm): F1 (vývody ohni v predpísanej vzdialenosti od tela poistky), C1, SW1, U3, C3, R1, R2, R5, Q1 (TO-220 naležato), lišty pre DFPlayer Pro.
2. ESP32-S3 vývojovú dosku **prispájkuj vodičmi priamo na jej plôšky, bez kolíkových líšt** (kapsa má výšku 13 mm): 3V3, GND, GPIO4 (MIC), GPIO5 (CTRL), GPIO6 (MICPWR) na J2.
3. Mikrofón MAX9814 na J3 (VDD, GND, OUT; GAIN a AR nezapájaj), reproduktor na LS1, LiPo + TP4056 na J1. Na TP4056 musí byť **R_PROG 3,3 kΩ** (nabíjací prúd 0,36 A).
4. Silikónové vodiče, všetky spoje v zmršťovacej bužírke, spodok dosky prelepený kaptonom; vývody pod doskou skráť na ≤ 3,5 mm.
5. Zopakuj testy z fázy A (body 4–7).
   ✅ Hrá po pískaní, ticho bez neho, po pustení tlačidla nič nie je pod napätím.

## Fáza C – Model a CAM

1. Zmeraj skutočné diely (ESP32-S3 doska, výšky nad doskou, LiPo, nabíjačka, reproduktor, mikrofón) a porovnaj s tabuľkou v návode krytu. Ak je diel väčší, uprav čísla na začiatku `nightjar_v2.py`.
2. Spusti `python3 nightjar_v2.py` (≈ 2,5 min) a skontroluj `report_v2.json`: `min_wall_ok` musí byť true a prekrytie dielov 0.
3. V Autodesk Fusion: *Insert Mesh* (mm), skontroluj dĺžku 313,2 mm; polotovar 333,3 × 120 × 60 mm na X −10, Y −10, Z 0.
4. CAM operácie podľa [Code Structure](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/implementacia/struktura-kodu#cam--autodesk-fusion); simuluj dráhy.

![Polotovar a polovica vtáka](../../img/stock_drawing.png)

## Fáza D – Drevo

1. Kúp **hobľovaný smrekový KVH hranol Si 60 × 120 mm** (Hornbach; 2,5 m = 3 vtáky, 4 m = 5 vtákov). Narezať ho dá aj obchod.
2. Zmeraj prierez (KVH ± 1 mm) a zadaj skutočný rozmer ako polotovar vo Fusion. Pri 59 mm ostáva nad vtákom stále 2,3 mm.
3. Nareŕ kusy **333,3 mm** (+ 3 mm na rez) – úsek **bez zubového spoja** a s čo najmenej hrčami v hlave a chvoste.
4. Deliaca plocha polovice je hobľovaná plocha hranola: over, že je rovná.
   ✅ Dva kusy priložené k sebe nemajú škáru.

## Fáza E – CNC, upnutie A: vnútro

**Bezpečnosť:** okuliare, odsávanie, žiadne voľné rukávy; nikdy nesiahať do priestoru stroja za chodu.

1. Upni polotovar deliacou plochou hore; skrutky alebo svorky len v 10 mm okraji.
2. Vyvŕtaj **dva registračné otvory** v okraji (na každom konci).
3. Kapsy Ø 8 frézou, otvory pre kolíky 4 × Ø 8,2 (15,5 mm), v ľavej polovici mriežka 19 × Ø 3,5 z dna kapsy reproduktora, drážka mikrofónu Ø 3 guľovou frézou.
4. **Na sucho vlož elektroniku** – doska na rímsach, ESP32-S3, LiPo, nabíjačka, reproduktor, mikrofón.
   ✅ Všetko sedí, nič nevyčnieva nad deliacu plochu, polovice sa na kolíkoch zatvoria bez škáry.

## Fáza F – CNC, upnutie B: vonkajšok

1. Otoč polotovar na registračné kolíky (deliaca plocha dole).
2. Hrubovanie s prídavkom 0,5 mm, dokončenie Ø 3 guľovou frézou s krokom 0,2 mm (ostré nástroje – smrek sa trhá). Pred posledným prechodom môžeš naniesť sanding sealer.
3. Nechaj **mostíky alebo tenkú vrstvu** pri deliacej ploche; dorež ručne.

![Lelek – model krytu v2](../../img/iso_front_left.png)

## Fáza G – Dokončenie

1. Odrež mostíky, zabrús P120 → P180 → P240 v smere vlákna; jemné rebierka na chrbte pri prechode krídel do chvosta odstráni brúsenie.
2. **Sanding sealer**, potom **červené moridlo**, **vosk** a **lak** (podľa obsluhy CNC). Nezatrieť mriežku, otvor mikrofónu, kapsy ani deliacu plochu.
3. **Hlavica tlačidla** (`nightjar_v2_button.stl`: kupola Ø 18 × 6 mm, štvorcový driek 8 × 8 mm, golier 14 × 14 × 3 mm) – z dreva alebo 3D tlač (PLA, PETG, PVB, PC blend carbon fiber).

## Fáza H – Montáž

1. **Pravá polovica:** LiPo do hlbokej kapsy na obojstrannú penovú pásku, TP4056 do zadku portom k USB kanálu.
2. **Ľavá polovica:** reproduktor membránou k mriežke (okraj tavným lepidlom alebo silikónom), mikrofón do hlavy kapsulou k deliacej ploche.
3. Do ľavej polovice vlož hlavicu tlačidla zvnútra, potom ESP32-S3 a dosku na rímsy; vodiče ulož do kanálov.
4. Kolíky **zalep len do jednej polovice** a polovice zatvor – pri servise sa rozoberú páčením v zárezoch na spodku.
   ✅ Tlačidlo sa voľne pohybuje a stláča SW1; nikde nie je holý vodič na dreve.

## Fáza I – Nabitie a uvedenie do prevádzky

1. Nabi článok cez micro-USB pod chvostom, **s pusteným tlačidlom** (nabíjací prúd 0,36 A).
2. Drž tlačidlo a zapískaj. 🐦
3. Vykonaj [testy T-01 až T-08](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/testovanie/testovacie-pripady) a zapíš výsledky.

**Navigation:** [⬆️ Implementation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
