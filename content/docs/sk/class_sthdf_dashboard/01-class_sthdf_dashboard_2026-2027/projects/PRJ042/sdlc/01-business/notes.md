---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "850659fc-559c-46b1-b86d-f7893f5a76b9"
dao: "class_sthdf_dashboard"
title: "notes"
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

# Business poznámky – motivácia

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d2-motivacia/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d2-motivacia/)

## Prečo práve lelek
Lelek lesný (*Caprimulgus europaeus*) je nočný vták s dokonalým maskovaním – cez deň sedí pozdĺž konára a splýva s kôrou.
Ľudia ho takmer nikdy nevidia, ale za teplých letných nocí počuť jeho monotónne „vrčanie“ na stovky metrov.
**Je to vták, ktorý existuje hlavne ako zvuk.** Preto dáva zmysel vyrobiť ho ako drevený objekt, ktorý mlčí – kým nedržíš tlačidlo a nezapískaš.

## Prečo drevo + CNC + elektronika
- Chcem si prejsť celým reťazcom digitálnej fabrikácie a spojiť ho s tým, čo viem (embedded).
- Drevený objekt so zvukom je zadanie, kde rozhodnutia v jednej vrstve (batéria) menia ostatné (firmvér, tvar dutiny, bezpečnosť) – ideálne na systémové myslenie.

## Dopady
- Pre mňa: zručnosti CAM/CNC, produktové myslenie, portfólio.
- Pre komunitu STHDF: KNIFE „zvuk + batéria v dreve“ a bezpečnostný checklist pre Li-ion v drevených objektoch.
- Pre osvetu: exponát, ktorý dá ľuďom počuť vzácny druh.

- [01 Stakeholder Analysis](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d2-motivacia/analyza-zainteresovanych-stran/)

## Ako sa návrh vyvíjal
Pôvodná motivácia (zvuk, batéria, drevo) ostáva. Najväčší prínos pre komunitu sa ukázal v **rozhodovaní, ktoré súčiastky vynechať, ktoré lacnejšie nahradiť a kedy pridať funkciu** (pískanie cez ESP32-S3), a v tom, že **veľkosť vtáka určí drevo, ktoré sa dá kúpiť**. Pozri [KNIFE blog](https://knifes.nightjar.gift/sk/knifes/).

## Model v Enterprise Architect

### D2 – Stakeholder Map

Okolo produktu „Nightjar: interactive cage-free bird“ je päť zainteresovaných strán.

![D2 – Stakeholder Map](../../img/nightjar_7d_d2_stakeholders.png)

- milovník vtákov / prírody
- ochranárska komunita
- predajca / distribútor (SK → EÚ)
- kupujúci darčeka
- vývojový a výrobný tím

Zdroj: balík **7D – Nightjar** v modeli Enterprise Architect, podrobne v [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/).

**Navigation:** [⬆️ Business](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
