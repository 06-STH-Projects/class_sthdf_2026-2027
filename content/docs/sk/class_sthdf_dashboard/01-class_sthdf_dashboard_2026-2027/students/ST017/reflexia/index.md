---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.391196+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "b9b21a83-984f-4482-b882-ecc69a18dcad"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "reflexia"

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
# 🪞 ST017 — Reflexia a spätná väzba

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/reflexia/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/student/reflexia/).

*(Priebežné poznámky – finálnu verziu doplním po odovzdaní v januári 2027.)*

1. **Čo bolo pre teba v tomto predmete/úlohe najľahšie?**
   Softvérová časť – firmvér pre ESP32-S3 a dokumentácia v Docusauruse sú veci, ktoré som už robil. Najľahšie bolo aj rozhodnúť sa *čo* vyrobiť: lelek bol jasný od prvého dňa.

2. **Čo bolo najťažšie a prečo?**
   *(doplním)* – očakávam, že 3D frézovanie tvaru tela (guľová fréza, stratégia dráh, vytrhávanie vlákien smreka) a presné zloženie polovíc na kolíky tak, aby šev nebol rušivý.

3. **Čo nové si sa naučil?**
   *(doplním)* – zatiaľ (aktualizované 15. 10. 2026: generovanie PCB skriptom a nezávislá kontrola proti schéme, SPICE simulácia vo Fritzingu, kompenzácia lacných dielov v obvode, TP4056 R_PROG ako nastavenie nabíjacieho prúdu, MOSFET v zemi záťaže, napájanie mikrofónu z pinu, prídavky materiálu a zaoblenia pre CNC od obsluhy): že dátové piny dokážu parazitne napájať vypnutý modul; že veľkosť vtáka určí dostupný hranol; ako čítať CAM stratégie.

4. **Ako by si postupoval inak, keby si mal začať odznova?**
   *(priebežne, 5. 10. 2026)* Skôr by som overil dostupnosť dielov v obchodoch – tri zo štyroch prekreslení dosky spôsobili zásoby, nie elektrotechnika. A drevo a postup by som prebral s obsluhou CNC hneď na začiatku – veľkosť vtáka nakoniec určil hranol, ktorý sa dá kúpiť.

5. **Ako to súvisí s tvojím projektom alebo budúcou praxou?**
   Naučil som sa navrhnúť produkt naprieč vrstvami – mechanika, elektronika, softvér, dokumentácia – a rozhodovať s ohľadom na celý systém (napr. výber batérie ovplyvnil firmvér aj tvar dreva). To je presne to, čo od inžiniera čakajú.

6. **Akú jednu vetu by si chcel, aby si z tohto zapamätali tvoji spolužiaci?**
   *„Zmeraj to pred tým, než to zavrieš do dreva.“*

7. **Čo by si odporučil na zlepšenie predmetu?**
   *(doplním)*

---

## Navigácia
- [↩️ Späť](../index.md)
