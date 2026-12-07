---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "0448944f-a758-4ddb-ab68-fcb28a14b702"
dao: "class_sthdf_dashboard"
title: "code links"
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

# Odkazy na kód / repozitáre

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

| Čo | Odkaz | Obsah |
|---|---|---|
| Dosky, firmvér a kryt | [github.com/iairu/ST-016-MOTHERBOARD](https://github.com/iairu/ST-016-MOTHERBOARD) | Fritzing súbory dosiek, `firmware/`, modely krytu (STL), návod krytu (PDF), nahrávka lelka |
| Dokumentácia | [github.com/iairu/PRJ-042-Documentation](https://github.com/iairu/PRJ-042-Documentation) | Docusaurus web: 7Ds, SDLC, KNIFE blog, karty súčiastok |
| Záverečná prezentácia | [github.com/iairu/PRJ-042-FinalPresentation](https://github.com/iairu/PRJ-042-FinalPresentation) | interaktívne slajdy (jeden HTML súbor), brand book |
| Nasadená dokumentácia | [knifes.nightjar.gift](https://knifes.nightjar.gift) | Vercel, nasadzuje sa z `main` |
| Nasadené slajdy | [slides.nightjar.gift](https://slides.nightjar.gift) | |
| Promo web | [nightjar.gift](https://nightjar.gift) | |

## Firmvér micro:bit V2

Odovzdávací balík `NightJar_Audio_Interaction.zip` obsahuje zdrojový kód, natrénovaný model, exportovaný INT8
model, firmvér, výstupy overenia a skompilovaný `firmware/build/NightJar_Microbit.hex`.

```powershell
python -m scripts.export_microbit --clean
.\firmware\sync_generated.ps1
.\firmware\test_host.ps1
.\firmware\build.ps1
.\scripts\audit_firmware_memory.ps1
```

## Videá

| Video | Odkaz |
|---|---|
| Ukážka vtáka pre záverečnú prezentáciu | [youtube.com/watch?v=NK0uEZWmzKk](https://www.youtube.com/watch?v=NK0uEZWmzKk) |
| Návod na vtáka (prezentácia) | [youtube.com/watch?v=OEStWu84tbY](https://www.youtube.com/watch?v=OEStWu84tbY) |
| Aktualizácia vtáka (micro:bit) | [youtube.com/watch?v=BzwhceRgwt4](https://www.youtube.com/watch?v=BzwhceRgwt4) |
| Prvé práce na vtákovi (ESP32) | [youtube.com/watch?v=6mqjNdsBB7U](https://www.youtube.com/watch?v=6mqjNdsBB7U) |

**Navigation:** [⬆️ Implementation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
