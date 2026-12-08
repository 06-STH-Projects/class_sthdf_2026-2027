---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "5aa13787-cd51-4a4c-b7a9-24eefa05bfc3"
dao: "class_sthdf_dashboard"
title: "slides"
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

[🏠 Domov](../../../index.md) · [⬅️ Nahor](../index.md)
# PRJ042 — Presentation

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

## Headline

**2026-PRJ-042-ST_017-ST_042-Nightjar**

![Nightjar – One bird. A thousand voices. No cages.](./img/slide-01-title.jpg)

Nightjar je malý dekoratívny vták, ktorý počúva: zapískaš a odpovie hlasom skutočného vtáka.
Jeden vták, tisíc hlasov, žiadne klietky.

- Interaktívne slajdy (ovládanie šípkami, živé ukážky v prehliadači): **[slides.nightjar.gift](https://slides.nightjar.gift)**
- Podklady a detail: [SDLC](../sdlc/index.md)

## Introduction

**2026-PRJ-042-ST_017-ST_042-Nightjar**

Pozorovaniu vtákov sa vo vybraných európskych krajinách venuje 2–9 % populácie, pritom je 1 z 9 druhov
ohrozený vyhynutím a 61 % druhov ubúda. Nightjar odpovedá na otázku, či sa dá tešiť z prítomnosti vtákov
bez toho, aby sme ich držali v zajatí: je to dekoratívny, vzdelávací a interaktívny predmet, ktorý rozpozná
ľudské pískanie priamo v zariadení a odpovie nahrávkou vtáka. Prototyp beží na micro:bite V2 v tele z 3D
tlače, drevená edícia sa frézuje na CNC; plastová edícia má stáť 39,90 € a drevená 69,90 €.

## Obsah

- [01-Business](../sdlc/01-business/index.md)
- [02-Top Level Architecture](../sdlc/02-top-level-architecture/index.md)
- [03-Solution Architecture](../sdlc/03-solution-architecture/index.md)
- [04-Analysis](../sdlc/04-analysis/index.md)
- [05-Design](../sdlc/05-design/index.md)
- [06-Implementation](../sdlc/06-implementation/index.md)
- [07-Testing & Verification](../sdlc/07-testing-verification/index.md)
- [08-Operation](../sdlc/08-operation/index.md)
- [09-Change Management](../sdlc/09-Change-Management/index.md)

## 01-Business

Prečo Nightjar, pre koho a či sa oplatí. Podrobne: [01-Business](../sdlc/01-business/index.md).

![Kontext a motivácia](./img/slide-02-ctx.jpg)

![Naše riešenie](./img/slide-03-sol.jpg)

![Cieľový trh a konkurencia](./img/slide-11-market.jpg)

![SWOT analýza](./img/slide-12-swot.jpg)

![Prienik na trh a ziskovosť](./img/slide-13-profit.jpg)

## 02-Top Level Architecture

Tlačidlo → mikrofón → mikrokontrolér s neurónovou sieťou → reproduktor, všetko v tele vtáka.
Podrobne: [02-Top Level Architecture](../sdlc/02-top-level-architecture/index.md).

![Obsah technickej časti](./img/slide-04-toc.jpg)

## 03-Solution Architecture

Dve cesty k tej istej funkcii: modulárna zostava s ESP32-S3 a jednodoskový micro:bit V2.
Podrobne: [03-Solution Architecture](../sdlc/03-solution-architecture/index.md).

![Zostava s vývojovou doskou ESP32-S3](./img/slide-06-esp.jpg)

![Zostava s micro:bitom V2](./img/slide-07-mb.jpg)

## 04-Analysis

Požiadavky, uskutočniteľnosť, riziká a bezpečnosť. Podrobne: [04-Analysis](../sdlc/04-analysis/index.md).

## 05-Design

Telo vtáka: otvor na USB (nabíjanie a dáta), kolík tlačidla napájania, otvory na reproduktor a mikrofón;
zámerne „bucľatý“ – 1,2× skutočnej veľkosti. Podrobne: [05-Design](../sdlc/05-design/index.md).

![3D tlač – telo vtáka](./img/slide-05-print.jpg)

## 06-Implementation

Firmvér, 3D tlač a CNC frézovanie drevenej edície. Podrobne: [06-Implementation](../sdlc/06-implementation/index.md).

![3D tlač – živá ukážka](./img/slide-09-print-live.jpg)

![Drevená edícia – stav frézovania](./img/slide-10-wood.jpg)

## 07-Testing & Verification

Živá ukážka rozpoznávania pískania na micro:bite. Podrobne: [07-Testing & Verification](../sdlc/07-testing-verification/index.md).

![Živá ukážka rozpoznávania pískania](./img/slide-08-whistle.jpg)

<iframe
  src="https://www.youtube-nocookie.com/embed/OEStWu84tbY"
  width="100%"
  height="480"
  title="Návod na vtáka (prezentácia)"
  loading="lazy"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowFullScreen
/>

[Pozrieť na YouTube: Návod na vtáka (prezentácia)](https://www.youtube.com/watch?v=OEStWu84tbY)

## 08-Operation

Ako sa Nightjar používa, nabíja a udržiava. Podrobne: [08-Operation](../sdlc/08-operation/index.md).

![Ideálny darček pre milovníkov vtákov](./img/slide-14-end.jpg)

## 09-Change Management

Od prvej dosky po micro:bit: čo sa menilo a prečo. Podrobne: [09-Change Management](../sdlc/09-Change-Management/index.md).

![Ďakujeme za pozornosť](./img/slide-15-thanks.jpg)

## Všetky snímky

| # | Snímka | Obsah |
|---|---|---|
| 1 | Title | Nightjar – One bird. A thousand voices. No cages. |
| 2 | Context & Motivation | 2–9 % populácie pozoruje vtáky; 1 z 9 druhov je ohrozený; 61 % druhov ubúda. |
| 3 | Our Solution | Interaktívna odpoveď na pískanie, 1 000+ druhov (budúca knižnica), plastová a drevená edícia. |
| 4 | Contents | YouTube demo, 3D tlač, zostava ESP32-S3, zostava micro:bit, živé ukážky, stav dreva. |
| 5 | 3D Print | Otvor na USB, kolík tlačidla, otvory na reproduktor a mikrofón; 1,2× skutočnej veľkosti. |
| 6 | ESP32-S3 Dev Board Setup | Seeed XIAO ESP32-S3, mikrofón, zosilňovač, reproduktor; drahšie kvôli logistike. |
| 7 | MicroBit Setup | micro:bit V2 má mikrofón, reproduktor, USB aj konektor batérie na jednej doske; logisticky lacnejšie. |
| 8 | Microbit Whistle Detection Live Demo | Živá ukážka so skutočným micro:bitom a spektrom miestnosti. |
| 9 | 3D Print Live Demo | Živá ukážka vytlačeného tela. |
| 10 | Wooden Carving Status Update | Drevenú edíciu frézujú zamestnanci SmartLabu z nášho dreva (OBI / Hornbach). |
| 11 | Target Market | ~150 000 pozorovateľov vtákov na Slovensku; 7,8–13,3 mil. v DE, NL, SE, IT, ES. |
| 12 | SWOT Analysis | Silné a slabé stránky, príležitosti, hrozby. |
| 13 | Market Penetration & Profitability | Plast 39,90 € (38 % hrubý zisk), drevo 69,90 € (65 %); scenáre 0,1 / 0,5 / 1,0 %. |
| 14 | Conclusion | Ideálny darček pre milovníkov vtákov. |
| 15 | Thank you | nightjar.gift, knifes.nightjar.gift, brand book. |
