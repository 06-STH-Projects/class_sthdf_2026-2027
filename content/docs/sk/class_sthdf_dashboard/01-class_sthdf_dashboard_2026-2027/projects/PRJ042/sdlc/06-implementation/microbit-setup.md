---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "55877d58-3ef8-4747-9692-fa49ded2c7c5"
dao: "class_sthdf_dashboard"
title: "microbit setup"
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

# KNIFE-021 – Príprava micro:bitu V2: nahranie a test firmvéru NightJar

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/knifes/knife-021/](https://knifes.nightjar.gift/sk/knifes/knife-021/)

> 📅 **2026-11-23** · stav: **hotové** (softvér overený, test na hardvéri čaká) · priorita: **vysoká** · ✍️ Aymeric

**Otázka:** projekt zvukovej interakcie NightJar je po softvérovej stránke hotový ([KNIFE-020](https://knifes.nightjar.gift/sk/knifes/knife-020/) opisuje predchádzajúcu fázu). Ako ho rozbehnúť na micro:bite V2?

**Krátka odpoveď:**
- **Nahrajte hotový `NightJar_Microbit.hex`**, podržte tlačidlo **A** a zapískajte.
- **Na prvý test na hardvéri netreba nič zostavovať ani pretrénovať.**
- **Stále otvorené:** ako sa správa na fyzickej doske. Pozri [čo skontrolovať](#4-check-on-the-physical-board).

## 🎬 Video – návod na vtáka (prezentácia)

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

## 1. Čo potrebujete

- **BBC micro:bit V2** (firmvér je zostavený pre V2, ktorý má mikrofón a reproduktor priamo na doske);
- micro-USB kábel, ktorý prenáša **dáta**, nielen napájanie;
- počítač;
- rozbalený `NightJar_Audio_Interaction.zip`, odovzdávací balík projektu.

Balík obsahuje konečný zdrojový kód, natrénovaný model, exportovaný INT8 model, firmvér, výstupy overenia a skompilovaný firmvér pre micro:bit.

## 2. Nahranie firmvéru {#2-flash-the-firmware}

1. Pripojte micro:bit k počítaču cez USB. Zobrazí sa ako disk s názvom `MICROBIT`.
2. Skopírujte na tento disk súbor z rozbaleného balíka:

   ```text
   firmware/build/NightJar_Microbit.hex
   ```

3. Počkajte, kým sa kopírovanie dokončí. micro:bit sa sám reštartuje a spustí nový firmvér.

:::tip
Ak sa na disku `MICROBIT` objaví súbor `FAIL.TXT`, nahranie zlyhalo. Otvorte ho a prečítajte si dôvod.
:::

## 3. Test správania

1. **Podržte tlačidlo A:** micro:bit počúva.
2. **Zapískajte smerom k mikrofónu.**
3. **Pískanie rozpoznané:** počúvanie sa zastaví a vták odpovie.
4. **Držte A ďalej:** po krátkej pauze znova začne počúvať.
5. **Pustite A:** systém sa vráti do nečinnosti.

```text
nečinnosť → držať A → počúvanie → pískanie rozpoznané → vták odpovie → pauza
                          ↑                                                │
                          └──────────────── A stále držané ────────────────┘

pustiť A → nečinnosť
```

## 4. Kontrola na fyzickej doske {#4-check-on-the-physical-board}

Softvérová stránka je hlásená ako overená:

| Položka | Hlásený výsledok |
|---|---|
| Zvukové okno | 1,25 s (model v KNIFE-020 používal 2 s) |
| Odložená testovacia množina | 100 % pre čisté podmienky, menovitý simulovaný micro:bit aj záťažový simulovaný micro:bit |
| Export INT8 | overený voči modelu FP32 |
| Vstupná časť v C++ a runtime modelu | overené testami so zlatými vektormi |
| Firmvér | úspešne skompilovaný pre micro:bit V2 |
| Rozloženie pamäte | auditované |

Podmienky micro:bitu v tomto teste sú **simulované**. Na skutočnej doske treba ešte overiť:

| Čo overiť | Navrhovaný test |
|---|---|
| Skutočné správanie mikrofónu | pískať z rôznych vzdialeností a rôzne hlasno |
| Skutočná latencia behu | čas od pískania po odpoveď vtáka |
| Falošné rozpoznania z hluku prostredia | držať A bez pískania: reč, ventilátor, klávesnica, hudba |
| Konečný prah pískania | porovnať nezachytené pískania s falošnými rozpoznaniami |
| Stabilita pri dlhom behu | opakovať cyklus počúvanie / odpoveď počas dlhého sedenia |

## 5. Opätovné zostavenie firmvéru (voliteľné)

Treba iba po zmene modelu alebo firmvéru. **Na prvý test na hardvéri netreba neurónovú sieť pretrénovať.**

Všetko spúšťajte z koreňa rozbaleného projektu. Skripty sú v PowerShelli (`.ps1`).

1. Exportujte model pre micro:bit:

   ```powershell
   python -m scripts.export_microbit --clean
   ```

2. Potom spustite skripty firmvéru v tomto poradí:

   ```powershell
   .\firmware\sync_generated.ps1
   .\firmware\test_host.ps1
   .\firmware\build.ps1
   .\scripts\audit_firmware_memory.ps1
   ```

3. Nahrajte znova zostavený `firmware/build/NightJar_Microbit.hex` ako v [kroku 2](#2-flash-the-firmware).

**Navigation:** [⬆️ Implementation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
