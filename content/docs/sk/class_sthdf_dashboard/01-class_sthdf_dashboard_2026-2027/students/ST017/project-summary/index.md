---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.390205+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "61bb5b6e-08ff-4e76-ae1c-972dc8996cf3"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "project summary"

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "ST017 Ondrej Špánik – projekt PRJ042 Nightjar"


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Ondrej Špánik"

# Zoznam autorov – generuje skript
authors:
  - "Ondrej Špánik"
  - "Aymeric Portal"


# 🗂 CLASSIFICATION ---------------------------------------------------

# Nadradená kategória – môže doplniť používateľ
category: ""

# Typ dokumentu (guide, case, tutorial...) – používateľ (voliteľné)
type: ""

# Priorita (low/medium/high) – voliteľné
priority: ""

# Tagy – odporúča sa 2–6 tagov.
# Typy tagov:
#   - rámce: knife, 7ds, sdlc, q12
#   - účel: tutorial, guide, pattern, case-study
#   - téma: git, backup, ai, communication
#   - úroveň: beginner, intermediate, advanced
tags: []


# 🌍 LOCALIZATION -----------------------------------------------------

# Jazyk dokumentu – doplní skript podľa štruktúry
locale: "sk"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-09-17 11:24"

# Dátum poslednej úpravy – dopĺňa človek
modified: "2026-12-07 14:45"

# Stav dokumentu – default "backlog"
status: "published"

# Viditeľnosť – default "public"
privacy: "public"


# ⚖ INTELLECTUAL PROPERTY -------------------------------------------

# Držiteľ práv k obsahu – dopĺňa skript
rights_holder_content: "Roman Kazicka"

# Systémový vlastník práv
rights_holder_system: "CAA / KNIFE / LetItGrow"

# Licencia
license: "CC-BY-NC-SA-4.0"

# Disclaimer
disclaimer: "Use at your own risk. Methods provided as-is; participation is voluntary and context-aware."

# Copyright
copyright: "© 2025 Roman Kazicka"


# 🔗 ORIGIN / PROVENANCE ---------------------------------------------

# Repozitár pôvodu
origin_repo: ""

# URL pôvodného repozitára
origin_repo_url: ""

# Commit pôvodu
origin_commit: ""

# Branch pôvodu
origin_branch: ""

# Systém pôvodu (CAA/KNIFE/STHDF…)
origin_system: "CAA"

# Pôvodný autor
origin_author: "Roman Kazicka"

# Importovaný zdroj
origin_imported_from: ""

# Dátum importu
origin_import_date: ""


# 🧱 RESERVED ---------------------------------------------------------

fm_reserved1: ""
fm_reserved2: ""
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

[🏠 Domov](../../../index.md) · [⬅️ Nahor](../)
# 📝 ST017 — Project Summary

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/zhrnutie-projektu/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/zhrnutie-projektu/).

> **Aktualizácia 2026-11-25 – prezentácia stavu.**
> - **Tím:** Ondrej Špánik a Aymeric Portal.
> - **Elektronika:** breadboard s ESP32-S3 ([KNIFE-018](https://knifes.nightjar.gift/sk/knifes/knife-018/)) nahrádza **micro:bit V2**, logisticky lacnejší, so zabudovaným mikrofónom a reproduktorom ([KNIFE-019](https://knifes.nightjar.gift/sk/knifes/knife-019/), [KNIFE-020](https://knifes.nightjar.gift/sk/knifes/knife-020/), [KNIFE-021](https://knifes.nightjar.gift/sk/knifes/knife-021/)).
> - **Kryt:** 3D tlač v 1,2× skutočnej veľkosti s otvorom na USB nabíjanie + dáta, kolíkom tlačidla napájania a otvormi na reproduktor a mikrofón.
> - **Drevo:** frézujú zamestnanci SmartLabu z vlastného dreva z OBI / Hornbachu; povrch na záverečnom slajde: lazúra Slovlux, orech.
> - Slajdy: [Pitch Presentation](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/pitch-prezentacia/). Časti nižšie opisujú októbrový plán v13.

> **Aktualizácia 2026-10-15 – zmeny voči schválenému zadaniu.**
> - **Elektronika:** doska **v13**: tlačidlo v napájaní, ESP32-S3 rozpozná pískanie cez mikrofón MAX9814 a MOSFETom zapne DFPlayer Pro; LiPo 500 mAh s TP4056 a tepelnou poistkou. Variant **v13L** napája USB vývojovej dosky.
> - **Rozpočet:** elektronika v13 ≈ 35,77 € (+ U3 a C3), v13L ≈ 30,34 € (plán 40–55 €); drevo ≈ 6,56 € na vtáka.
> - **Drevo:** namiesto dvoch zlepených bukových dosiek **hobľovaný smrekový KVH hranol 60 × 120 mm** z Hornbachu – OBI ani Hornbach nemajú hrubé tvrdé drevo.
> - **Kryt:** Nightjar v2, 313 × 113 × 100 mm, dve polovice spojené bukovými kolíkmi (dajú sa rozobrať); dokončenie moridlo + vosk + lak podľa obsluhy CNC.
> - **Batéria:** nabíjanie v tele cez micro-USB pod chvostom namiesto výmeny článku poklopom – CR-04 sa nerieši, otvorené v [Change Request](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/sdlc/riadenie-zmien/poziadavka-na-zmenu) (CR-05).
> - Vývoj krok za krokom: [KNIFE blog](https://knifes.nightjar.gift/sk/knifes/).


## 🔖 Identifikácia
## 1️⃣ Názov projektu
*(Jasný, výstižný, inšpiratívny – ako by sa mal objaviť na plagáte.)*
- **Názov projektu:** `PRJ_016_Lelek_ST016` – **LELEK: drevený vták, ktorý spieva**
- **Stručný popis:** Z dvoch kusov smrekového hranola vyfrézujem na CNC lelka lesného (313 × 113 × 100 mm).
  V tele má reproduktor, MP3 prehrávač, mikrofón s ESP32-S3 a nabíjateľný LiPo článok (micro-USB pod chvostom).
  Keď držíš drevené tlačidlo na chrbte a zapískaš, zahrá svoje typické nočné vrčanie.

![LELEK](../img/lelek-hero.svg)

## 2️⃣ Členovia tímu

| ST ID | Meno | Rola v tíme | Kompetencie |
|-------|------|-------------|-------------|
| ST017 | Ondrej Špánik | Project Lead, Developer, Designer | CAD/CAM, CNC, ESP32 firmvér, návrh dosiek, dokumentácia |
| ST042 | Aymeric Portal | ML a zvukový firmvér, biznis analýza | rozpoznávanie pískania (DS-CNN, micro:bit V2), analýza trhu, SWOT, ziskovosť |
| – | Aymeric Portal | Audio hardvér, rozpoznávanie pískania | micro:bit V2, strojové učenie (KNIFE-019 až 021) |

Konzultácie s vyučujúcim a obsluhou CNC dielne.

## 3️⃣ Motivácia tímu
- **Prečo tento projekt?** Chcem prejsť celým reťazcom digitálnej fabrikácie na jednom hmatateľnom kuse – od 3D modelu po namorený a nalakovaný výrobok – a spojiť ho s tým, čo viem: embedded softvérom.
- **Osobný zmysel:** Lelek lesný je vták, ktorého takmer nikto nevidel, ale kto ho raz počul za letnej noci, nezabudne. Chcem ten zážitok „zabaliť do dreva“.
- **Prečo je projekt dôležitý:** Ukazuje, že IT študent dokáže navrhnúť *celý* produkt (mechanika + elektronika + softvér + dokumentácia), nie len softvér.
- **Aký problém rieši:** Existujúce návody „drevená vec, ktorá hrá“ končia pri breadboarde a USB kábli. Chýba riešenie, ktoré v pokoji nič neodoberá, dá sa otvoriť a opraviť a vyzerá ako kus dreva.

## 4️⃣ Cieľ a pridaná hodnota projektu
- **Finálny cieľ:** Funkčný lelek zo smreka (313 × 113 × 100 mm), namorený a nalakovaný, s drevenou hlavicou tlačidla na chrbte. Keď držíš tlačidlo a zapískaš, zahrá 6 s nahrávky; po pustení tlačidla nič nie je pod napätím.
- **Ako spoznáme úspech:**
  1. držím tlačidlo, zapískam → do 3 s hrá zvuk, počuteľný v tichej miestnosti na 5 m (odhad ≈ 1,8 s);
  2. bez pískania alebo po pustení tlačidla je ticho (rozpoznávanie odolá reči, tlieskaniu aj vlastnému vrčaniu);
  3. článok sa nabije cez micro-USB pod chvostom bez rozoberania vtáka;
  4. polovice sa dajú rozobrať na servis (kolíky lepené len v jednej polovici) a šev nie je z 1 m rušivý;
  5. celý postup je zdokumentovaný tak, že ho zopakuje iný študent (KNIFE);
  6. bezpečnostný checklist (poistka, nabíjací prúd, steny ≥ 6 mm, meranie napätí) je splnený pred vložením článku.

## 5️⃣ Popis riešenia
- **Mechanika:** hobľovaný smrekový KVH hranol 60 × 120 mm (Hornbach); každá polovica z kusu 333 × 120 × 60 mm (10 mm prídavok v X/Y, 3 mm v Z). Kapsy zvnútra Ø8 frézou (vnútorné rohy R4), tvar zvonku Ø3 guľovou frézou s krokom 0,2 mm, 4 bukové kolíky Ø8 × 30, dokončenie moridlo + vosk + lak.
- **Elektronika (v13):** tlačidlo SW1 v batériovej vetve, LiPo 503035 + TP4056 + poistka F1 77 °C, LDO MCP1700 3,3 V, ESP32-S3 N8R2 s mikrofónom MAX9814 (napájaný z GPIO6), MOSFET IRLB4030 v zemi prehrávača DFPlayer Pro, reproduktor 40 mm cez R1 ∥ R2 = 5 Ω, C1 470 µF. Súčiastky nižšie.
- **Softvér:** `firmware/whistle/whistle.ino` (`LELEK_BOARD 13`) – rozpoznanie pískania z mikrofónu, potom mikrofón vypnúť, prehrávač zapnúť na 7 s; zatiaľ neskompilované. Neurónová sieť (CNN) na ESP32-S3 je backlog ([KNIFE-009](https://knifes.nightjar.gift/sk/knifes/knife-009/)).
- **Bezpečnosť:** chránený článok, tepelná poistka 77 °C, nabíjací prúd 0,36 A, steny ≥ 6,4 mm, v pokoji nič pod napätím. Nehorľavá výstelka kapsy je otvorená (CR-05, R12).
- **Nástroje:** Blender (sochársky model), Python (`nightjar_v2.py` – úprava modelu, kapsy, kontrola stien), Autodesk Fusion (CAM), CNC fréza v dielni, Fritzing 1.0.8 + ngspice + Python generátory dosiek, Arduino IDE (ESP32-S3), Audacity, Docusaurus.

![Architektúra v13](../img/architecture-v13.svg)

![Lelek – model krytu v2](../img/iso_front_left.png)

## 6️⃣ Projektový plán
- Odhadovaný čas na prácu: _6–8 hodín / týždeň_
- Predpokladaný stav v čase prezentácie: _funkčný produkt (finálny kus zo smreka) + dokumentácia + KNIFE_
- Hlavné míľniky:
  - [x] Príprava (téma, Project Summary, výber dielov)
  - [ ] Implementácia (model ✅, doska v13 navrhnutá a simulovaná ✅, stavba elektroniky, CNC, finálny kus)
  - [ ] Testovanie (pískanie, zvuk, nabíjanie, rozobratie)
  - [ ] Prezentácia (pitch, finálna prezentácia, reflexia)

![Harmonogram](../img/timeline.svg)

### 📅 Míľniky a výstupy
- **Do januára dodáme:**
  - [ ] finálny kus zo smreka s funkčnou elektronikou v13
  - [ ] prezentáciu (pitch + finálna) a krátke video z výroby
  - [ ] dokumentáciu (tento web: 7Ds, SDLC, KNIFE blog, fotky z procesu)

| Míľnik | Termín | Výstup |
|---|---|---|
| M1 | 5. 10. 2026 | Project Summary + téma KNIFE schválené |
| M2 | 19. 10. 2026 | 3D model + CAM dráhy, diely objednané (model v2 hotový 14. 10.) |
| M3 | 2. 11. 2026 | Elektronika na breadboarde: pískanie → vrčanie, napätia zmerané |
| M4 | 16. 11. 2026 | CNC: prvý kus z hranola vyfrézovaný |
| M5 | 30. 11. 2026 | Pitch prezentácia |
| M6 | 7. 12. 2026 | Finálny kus namorený a nalakovaný, elektronika vložená |
| M7 | 14. 12. 2026 | Testy, dokumentácia, KNIFE publikovaný |
| M8 | január 2027 | Finálna prezentácia + reflexia |

## 7️⃣ Zákazník a hodnoty
- **Používateľ:** ľudia, ktorí majú radi prírodu a dizajnové drevené predmety – darček, dekorácia do interiéru, exponát pre ornitologické krúžky a náučné chodníky.
- **Čo mu to prinesie:** zvuk, ktorý bežne nepočuť (lelek je nočný a vzácny), v predmete, ktorý sa dá vziať do ruky a „privolať“ pískaním; nabíjanie cez micro-USB; žiadna elektronika navonok.

## 8️⃣ Očakávané výstupy
- **Dokumentácia:** tento web (7Ds + SDLC + Q12), KNIFE článok a KNIFE blog, README v repozitári, fotodokumentácia každého kroku výroby.
- **Artefakty:** Blender model a STL polovíc v machine pose + polotovary (`stl_v2/`), návod krytu (`NIGHTJAR_V2_GUIDE.pdf`), CAM súbory, schéma, breadboard a PCB v13 / v13L (Fritzing), firmvér `whistle.ino`, kusovník s cenami a dodávateľmi, finálny lelek, drevené tlačidlo.

## 📚 Kontext
- KNIFE: [Zvuk v dreve](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/prinos-znalosti/), [KNIFE blog](https://knifes.nightjar.gift/sk/knifes/)
- DFPlayer Pro (DFR0768), ESP32-S3, MAX9814, TP4056; xeno-canto – nahrávky lelka lesného
- Inšpirácie: drevené „singing bird“ hračky, exponáty s tlačidlom v múzeách prírody

## 🧭 Riziká a závislosti
- **Riziká:** vytrhané vlákna smreka pri 3D frézovaní; zubový spoj alebo hrča v polotovare; rozmery ESP32-S3 dosky a výšky dielov sa líšia od predpokladov (kapsy); rozpoznávanie pískania reaguje na stály tón 2 kHz (rúra, telefón); firmvér ešte neskompilovaný; **Li-ion incident v drevenom tele** (vrstvy ochrany – viď [D4 Design](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d4-navrh/)).
- **Na čom závisí:** dostupnosť CNC frézy v dielni (rezervácie), spájkovačka a multimeter (KNIFE-007), nákup hranola, kvalitná nahrávka s CC licenciou.
- Podrobnejšie: [7Ds → D1 → Decisions → Risks](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d1-riadenie/rozhodnutia/rizika/)

## 9️⃣ Reflexia a ďalšie kroky
- **Čo očakávam, že sa naučím:** CAM stratégie pre mäkké drevo, morenie a lakovanie, návrh batériového zariadenia, ktoré v pokoji nič neodoberá, rozpoznávanie zvuku na mikrokontroléri, disciplínu dokumentovať priebežne.
- **Ako by sa projekt mohol rozvíjať:** séria vtákov s rovnakou „kazetou“ elektroniky (sova, dudok, kukučka); CNN na ESP32-S3 namiesto ručne písaného detektora (KNIFE-009); pre náučný chodník viac zvukov.

## 🔌 Súčiastky v13 (batéria)

*Interaktívne karty súčiastok sú v pôvodnej dokumentácii: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/zhrnutie-projektu/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/zhrnutie-projektu/).*

---

## Navigácia
- [↩️ Späť](../index.md)
