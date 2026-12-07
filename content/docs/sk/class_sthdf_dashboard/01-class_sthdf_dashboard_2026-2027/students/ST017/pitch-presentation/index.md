---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.391493+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "5245b303-93af-43f2-b3ab-e5993c875050"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "pitch presentation"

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
# 🎤 ST017 — Pitch Presentation

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/pitch-prezentacia/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/pitch-prezentacia/).

## 🐦 Prezentácia stavu – „Wooden Nightjar with Churr on Whistle“ (november 2026)

**Ondrej Špánik, Aymeric Portal** · FIIT STU SMVIT/STHDF 2026/27

![Titulný slajd: drevený lelek s rozpoznávaním pískania](../img/title.jpg)

Obsah: 3D tlač → zapojenie ESP32-S3 → zapojenie micro:bitu → živé demo rozpoznávania pískania na micro:bite → živé demo 3D tlače → stav frézovania z dreva.

### 3D tlač

![3D model s kolíkom tlačidla, otvorom na USB a otvormi na reproduktor a mikrofón, vedľa smrekový hranol](../img/3d-print.jpg)

- otvor na USB nabíjanie + dáta,
- kolík tlačidla napájania na chrbte („press me“),
- otvory pre reproduktor a mikrofón,
- **1,2× skutočná veľkosť**.
- Drevo na finálneho vtáka na slajde: smrekový hranol KVH NSI 60 × 120 mm, od 5,05 € s DPH za 1 m kus.

### Zapojenie ESP32-S3

![Breadboard s XIAO ESP32-S3, zosilňovačom, mikrofónom, rezistormi, reproduktorom a náhradným displejom](../img/esp32-s3-dev-board.jpg)

- Seeed XIAO ESP32-S3, zosilňovač, mikrofón, rezistory a reproduktor na breadboarde; po stlačení tlačidla doska počúva, či niekto pískne.
- Náhradný displej slúži len na kontrolu, či je napájanie stabilné.
- **Drahšie kvôli logistike.** Podrobnosti: [KNIFE-018](https://knifes.nightjar.gift/sk/knifes/knife-018/), [KNIFE-019](https://knifes.nightjar.gift/sk/knifes/knife-019/).

### Zapojenie micro&#58;bitu

![micro:bit V2 pri 3D vytlačenom tele: batéria, napájanie, USB, mikrofón a reproduktor](../img/microbit.jpg)

- Použité časti micro:bitu V2: konektor batérie, tlačidlo napájania, USB, mikrofón, reproduktor. Ostatné komponenty zostávajú nevyužité.
- USB lícuje s otvorom vo vytlačenom tele.
- **Logisticky lacnejšie.** Podrobnosti: [KNIFE-019](https://knifes.nightjar.gift/sk/knifes/knife-019/) (prečo prechod), [KNIFE-020](https://knifes.nightjar.gift/sk/knifes/knife-020/) (rozpoznávanie pískania), [KNIFE-021](https://knifes.nightjar.gift/sk/knifes/knife-021/) (nastavenie).

### Živé ukážky

1. rozpoznávanie pískania na micro:bite
2. 3D tlač

### Stav frézovania z dreva

![CNC fréza v SmartLabe a frézovacie nástroje](../img/wood-carving.jpg)

- Frézovanie robia zamestnanci SmartLabu na svojej CNC fréze.
- Používame vlastné drevo z OBI / Hornbachu.

### Povrchová úprava

![Štetec a tenkovrstvová lazúra Slovlux, odtieň orech](../img/finish.jpg)

Záverečný slajd ukazuje povrchovú úpravu: tenkovrstvová lazúra Slovlux s ľanovým olejom a voskom, odtieň orech.

Odkazy: [nightjar.gift](https://nightjar.gift) · [knifes.nightjar.gift](https://knifes.nightjar.gift)

---

## 1. Problém
- Lelka lesného počulo za letnej noci veľa ľudí – a takmer nikto ho nevidel. Jeho zvuk je zážitok, ktorý sa nedá „ukázať“.
- Drevené dekorácie sú nemé; „hrajúce“ elektronické hračky sú plastové, s USB káblom a batériou, ktorá je po mesiaci prázdna.
- Návody na internete končia pri breadboarde – nikto nerieši, ako to má vydržať, dať sa otvoriť a opraviť.

## 2. Riešenie
- **LELEK** – lelek lesný (313 × 113 × 100 mm) vyfrézovaný na CNC z dvoch kusov smrekového hranola, spojených bukovými kolíkmi.
- **Drž tlačidlo a zapískaj:** ESP32-S3 počúva mikrofón MAX9814 a až po rozpoznaní pískania zapne MP3 prehrávač DFPlayer Pro – lelek zavrčí 6 s.
- **Pustené tlačidlo = všetko vypnuté:** tlačidlo je v batériovej vetve, v pokoji nič neodoberá.
- **Nabíjateľný LiPo 500 mAh** s ochranou a tepelnou poistkou 77 °C, nabíjanie cez micro-USB pod chvostom (0,36 A).
- **Drevená hlavica tlačidla** na chrbte, presne na švíku polovíc; dokončenie moridlo + vosk + lak.

![Ako to funguje](../img/architecture-v13.svg)

![Model krytu v2](../img/iso_front_left.png)

## 3. Hodnota
- **Pre majiteľa:** zvuk vzácneho nočného vtáka v predmete, ktorý vyzerá ako socha, nie ako gadget; „privolá“ sa pískaním; nabíja sa cez micro-USB.
- **Pre vzdelávanie:** exponát pre náučné chodníky, školy, ornitologické krúžky – „drž, zapískaj a počúvaj“.
- **Pre komunitu STHDF:** overený postup (KNIFE) *drevo z hobby marketu + zvuk + batéria*, ktorý sa dá použiť na akýkoľvek objekt.

## 4. Biznis model
- *(hypotéza)* Malosériová výroba na objednávku: **89–129 €** za kus (elektronika ≈ 36 € (v13), drevo ≈ 6,56 €, kolíky a povrchová úprava ≈ 5 €, ≈ 4 h práce vrátane CNC času).
- Z jedného 2,5 m hranola sú 3 vtáky, zo 4 m hranola 5.
- Personalizácia: iný druh vtáka (sova, dudok, kukučka), iný zvuk, gravírované venovanie.
- B2B: sady 5–10 vtákov pre náučný chodník / múzeum s jednotnou „kazetou“ elektroniky; variant v13L na USB pre stále expozície.

## 5. Tím
- **Ondrej Špánik (ST017)** – posledný ročník inžinierskeho štúdia, FIIT STU. Embedded softvér + Git/dokumentácia ako silné stránky, práca s drevom ako vášeň, CNC ako nová zručnosť, ktorú si na tomto projekte osvojím.
- **Aymeric Portal** – micro:bit V2 a rozpoznávanie pískania (KNIFE-019 až 021).
- Konzultácie: vyučujúci STHDF, obsluha CNC dielne.

## 6. Call to action
- **Čas:** 2 rezervované bloky na CNC fréze (dve strany každej polovice).
- **Feedback:** na tvar tela, chvosta a umiestnenie zvukovej mriežky – a na to, či je „zapískaj“ zábavné alebo otravné.
- **Peniaze:** projekt financujem sám (rozpočet pod 70 €); privítam zapožičanie spájkovačky a multimetra.

## 🛠️ Štruktúra pitchu
1. **Problém** – zvuk, ktorý sa nedá ukázať; nemé drevo vs. plastové gadgety.
2. **Riešenie** – LELEK: hranol, CNC, drž tlačidlo a zapískaj, LiPo s nabíjaním, drevená hlavica tlačidla.
3. **Trh / Kontext** – darček / dekorácia, vzdelávanie, komunita makerov.
4. **Tím** – kto som, čo viem, čo sa učím.
5. **Výzva** – CNC čas, feedback, náradie.

## ⏱️ Časovanie
- Max 5–7 minút na prezentáciu
- 2–3 minúty Q&A

## 📊 Podklady
- 5 slajdov: (1) zvuk lelka – pustiť 5 s nahrávky naslepo, (2) problém, (3) riešenie + bloková schéma v13, (4) rozpočet a plán, (5) call to action
- 1 demo / ukážka výsledku: **breadboard, ktorý po pískaní zavrčí** (míľnik M3) a vyfrézovaná polovica, ak už bude

## 🧭 Tipy
- Menej textu, viac vizualizácií – schémy a rendery krytu sú pripravené.
- Jedna hlavná myšlienka na slide – *„drž, zapískaj a lelek zavrčí“*.
- Začať zvukom, nie slovami.

## 🎞️ Podklady na slajdy (aktualizované 2026-10-15)
1. **Vývoj dosky v skratke:** v1 (84 × 62 mm) → v6 (bez mikrokontroléra, 4 súčiastky) → v9 (pískanie cez mikrofón) → v13 (mikrofón vypnutý počas hrania, všetko vypnuté po pustení tlačidla); detaily v [KNIFE blogu](https://knifes.nightjar.gift/sk/knifes/).
2. **Kryt:** sochársky model v Blenderi → upravený skriptom pre CNC (hlava dopredu, bez nôh, bez podrezaní, R4 rohy) → polovice v polotovaroch 333 × 120 × 60 mm.
3. **Drevo:** prečo smrekový KVH z Hornbachu a nie buk (dostupnosť hrubých prierezov).
4. **Súčiastky a cena:** karty nižšie (v13 ≈ 35,77 €, v13L ≈ 30,34 €).
5. **Demo:** simulácia vo Fritzingu a odhad času od stlačenia po zvuk (≈ 1,8 s).

### Súčiastky v13 (rozpočet na slajd 4)

*Interaktívne karty súčiastok sú v pôvodnej dokumentácii: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/pitch-prezentacia/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/pitch-prezentacia/).*

---

## Navigácia
- [↩️ Späť](../index.md)
