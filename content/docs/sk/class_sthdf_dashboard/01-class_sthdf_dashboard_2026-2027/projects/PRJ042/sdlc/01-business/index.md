---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "28660478-b98b-4aa8-9a30-ecdc1aa445da"
dao: "class_sthdf_dashboard"
title: "01 business"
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

# 01-Business

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

- [Business poznámky – motivácia](./notes.md)
- [Ciele a očakávania](./goals.md)
- [Analýza zainteresovaných strán](./stakeholders.md)
- [Analýza trhu a ziskovosť](./market-analysis.md)
- [SWOT](./swot.md)

**Navigation:** [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)

## Názov projektu: Nightjar – interaktívny vták bez klietky

*One bird. A thousand voices. No cages.*

![Nightjar – naše riešenie](../../presentation/img/slide-03-sol.jpg)

## Vtáky dnes

![Kontext a motivácia](../../presentation/img/slide-02-ctx.jpg)

- **2–9 %** populácie sa vo vybraných európskych krajinách venuje pozorovaniu vtákov.
- **1 z 9** druhov vtákov je celosvetovo ohrozený vyhynutím (BirdLife International 2025).
- **61 %** druhov vtákov má klesajúcu populáciu.
- Vtáky sa napriek tomu chovajú v klietkach. **Dá sa tešiť z prítomnosti vtákov bez zajatia?**

![D3 – Problem & Context Analysis (Enterprise Architect)](../../img/nightjar_7d_d3_problem.png)

## Project Summary

Nightjar (lelek) je malý dekoratívny vták, ktorý počúva. Keď používateľ podrží tlačidlo a zapíska, zariadenie
pískanie rozpozná priamo v sebe – malou neurónovou sieťou na mikrokontroléri, bez internetu a bez mobilnej
aplikácie – a odpovie hlasom skutočného vtáka. Produkt spája dekoráciu, vzdelávanie a interakciu: stojí na
poličke ako drevený alebo plastový objekt a ožije až vtedy, keď sa mu človek prihovorí.

Pôvodne išlo o jeden drevený kus lelka lesného (*Caprimulgus europaeus*) – vtáka, ktorý existuje hlavne ako
zvuk. Počas semestra sa z neho stal návrh produktu s dvoma edíciami, cenou, cieľovým trhom a plánom knižnice
1 000+ druhov.

## Základný opis fungovania systému

1. Používateľ podrží tlačidlo na tele vtáka – zariadenie sa zapne a počúva.
2. Mikrofón sníma zvuk, firmvér z neho počíta log-Mel príznaky a neurónová sieť (DS-CNN, INT8) vyhodnotí, či ide o pískanie.
3. Po rozpoznaní pískania reproduktor prehrá odpoveď vtáka; po krátkej pauze zariadenie znova počúva.
4. Po pustení tlačidla sa zariadenie vráti do nečinnosti a nič neodoberá.

## Projektový tím

| ST ID | Člen | Rola |
|---|---|---|
| ST017 | Ondrej Špánik | hardvér (dosky v1 – v18), kryt a 3D model, 3D tlač a CNC, prezentácia a dokumentácia |
| ST042 | Aymeric Portal | rozpoznávanie pískania (dataset, DS-CNN, firmvér micro:bit V2), diagnostika zvukového hardvéru, analýza trhu, SWOT a ziskovosť |

## Hlavné ciele projektu

![D1 – Goals & Success Criteria (Enterprise Architect)](../../img/nightjar_7d_d1_goals.png)

| Cieľ | Kritérium úspechu |
|---|---|
| Reagovať na ľudské pískanie | spoľahlivá detekcia priamo v zariadení (TinyML) |
| Štart na Slovensku, expanzia do EÚ | marža 38 % (plast) / 65 % (drevo) |
| Bez klietok, dekoratívny a vzdelávací | knižnica 1 000+ druhov (roadmapa) |

## Zámer projektu a pridaná hodnota

- **Pre milovníkov vtákov a prírody:** hlas vtáka doma bez zvieraťa v zajatí.
- **Pre kupujúcich darčekov:** pekný predmet, ktorý prekvapí – reaguje na človeka.
- **Pre ochranársku komunitu a osvetu:** exponát, ktorý dá ľuďom počuť vzácny druh.
- **Pre komunitu STHDF:** zdokumentovaný postup „zvuk + batéria + AI v dreve“ ako KNIFE.

![D2 – Stakeholder Map (Enterprise Architect)](../../img/nightjar_7d_d2_stakeholders.png)

## Cieľový trh a konkurencia

Segmenty: **milovníci vtákov**, **milovníci prírody** a **kupujúci darčekov**. Štart na Slovensku
(~150 000 pozorovateľov vtákov), potom expanzia do Európy (7,8–13,3 mil. v Nemecku, Holandsku, Švédsku,
Taliansku a Španielsku; zdroje CBI 2026, Eurostat 2025).

![Cieľový trh a konkurenčné postavenie](../../presentation/img/slide-11-market.jpg)

| Produkt | Cena | Poznámka |
|---|---|---|
| Zwitscherbox | 49–65 € | dekoratívny, nepočúva |
| Wild Republic | 13,99 € | plyšová hračka, zvuk na tlačidlo |
| Merlin Bird ID | zadarmo | aplikácia, nie predmet |
| **Nightjar Plastic** | **39,90 €** | dekoratívny aj interaktívny |
| **Nightjar Wood** | **69,90 €** | dekoratívny aj interaktívny |

## SWOT

![SWOT produktu Nightjar](../../img/nightjar_swot_commercial.png)

| | Pomáha | Škodí |
|---|---|---|
| **Vnútorné** | **S:** interaktívna vložená AI; dekoratívny dizajn; nízke výrobné náklady; koncept šetrný k zvieratám | **W:** obmedzené interné úložisko; predindustriálny prototyp; citlivosť na akustické prostredie |
| **Vonkajšie** | **O:** etablovaný trh pozorovania vtákov; trh darčekov a dekorácií; expanzia do Európy; rozšíriteľná knižnica zvukov | **T:** etablovaná konkurencia; bezplatné mobilné aplikácie; licenčné obmedzenia na nahrávky |

## Ziskovosť

![Prienik na trh a ziskovosť](../../presentation/img/slide-13-profit.jpg)

| | Plast | Drevo |
|---|---|---|
| Maloobchodná cena | 39,90 € | 69,90 € |
| DPH 23 % | 7,46 € | 13,07 € |
| Výrobný náklad (sériová výroba) | 20,00 € | 20,00 € |
| Hrubý zisk | 12,44 € (38 %) | 36,83 € (65 %) |

Pri podiele 0,1 % slovenských pozorovateľov vtákov ide o 150 kusov a ~6 700 € tržieb, pri 1 % o 1 500 kusov,
~67 000 € tržieb a ~37 000 € hrubého zisku (predaj plast / drevo 50 : 50). Čísla sú odhady, nie prognóza.

## Rozsah projektu

**V rozsahu:**
- funkčný prototyp rozpoznávania pískania na zariadení (micro:bit V2) so zvukovou odpoveďou;
- telo vtáka z 3D tlače a drevená edícia frézovaná na CNC;
- návrh dosky a krytu, firmvér, kusovník, dokumentácia (7Ds, SDLC, KNIFE blog);
- obchodný rámec: trh, konkurencia, SWOT, jednotková ekonomika.

**Mimo rozsahu:**
- sériová výroba a certifikácia (CE);
- knižnica 1 000+ druhov – zatiaľ jedna odpoveď;
- bezdrôtové funkcie a mobilná aplikácia.

## Vyplnená šablóna 7Ds v Enterprise Architect

Export z balíka **PRJ-042 / NightJar** v triednom modeli Enterprise Architect (úplná šablóna 7Ds, D1–D7), vyplnený podľa dokumentácie projektu v decembri 2026. Všetky diagramy: [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/).

![Prehľad – zhrnutie projektu a odkazy na D1–D7](../../img/ea/nightjar_ea_00_overview.png)

*Prehľad – zhrnutie projektu a odkazy na D1–D7*

![D1 – Ciele G1–G7 a očakávania](../../img/ea/nightjar_ea_d1_goals.png)

*D1 – Ciele G1–G7 a očakávania*

![D1 – Míľniky M1–M8 (zelená = hotovo, žltá = rozpracované)](../../img/ea/nightjar_ea_d1_milestones.png)

*D1 – Míľniky M1–M8 (zelená = hotovo, žltá = rozpracované)*

![D1 – Kľúčové rozhodnutia s alternatívami a dôvodmi](../../img/ea/nightjar_ea_d1_decisions.png)

*D1 – Kľúčové rozhodnutia s alternatívami a dôvodmi*

![D1 – SWOT projektu NightJar](../../img/ea/nightjar_ea_d1_swot.png)

*D1 – SWOT projektu NightJar*

![D1 – Opatrenia a riziká R1–R14, ktoré zmierňujú](../../img/ea/nightjar_ea_d1_risks_measures.png)

*D1 – Opatrenia a riziká R1–R14, ktoré zmierňujú*

![D2 – Stakeholderi](../../img/ea/nightjar_ea_d2_stakeholders.png)

*D2 – Stakeholderi*
