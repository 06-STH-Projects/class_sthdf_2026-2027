---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "8efd249c-2dec-43bd-bc10-5d633e9a4c9b"
dao: "class_sthdf_dashboard"
title: "lessons learned"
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
sidebar_position: 4
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Poučenia – dobrá a zlá prax

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/) · [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/dobra-prax/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/dobra-prax/) · [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/zla-prax/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/zla-prax/) · [knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/riesenie-problemov/](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/riesenie-problemov/)

## D7 – Lessons Learned

Získané poznatky a odporúčania – dopĺňam priebežne.

- [01 Best Practice](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/dobra-prax/)
- [02 Bad Practice](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/zla-prax/)
- [03 Questions](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/otazky/)
- [04 Proposals](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/navrhy/)
- [05 Next Steps](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/dalsie-kroky/)
- [06 How To](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/navody/)
- [07 Troubleshooting](https://knifes.nightjar.gift/sk/sthdf/ST-016-OndrejSpanik/projekty/7ds/d7-poucenia/riesenie-problemov/)
- Aktualizované 2026-10-15: poučenia z dosiek v1 až v13 a krytu v2 sú v Best/Bad Practice, Troubleshooting a v [KNIFE blogu](https://knifes.nightjar.gift/sk/knifes/).

### Model v Enterprise Architect

#### D7 – Lessons Learned

Dve vetvy: čo si ponechať a čomu sa vyhnúť.

![D7 – Lessons Learned](../../img/nightjar_7d_d7_lessons.png)

- **Best practice:** RAM buffer union drží pamäť pod 128 KiB; boot INT8 golden self-test chytá regresie; N-okennový debounce potláča falošné pískanie.
- **Pitfalls:** vlastná ESP32-S3 doska odložená → micro:bit v2; CODAL `printf` nepozná `%u/%l`, ladenie je pomalšie; nestatické ISR objekty: výmena zásobníka fiber poškodí pamäť.

Zdroj: balík **7D – Nightjar** v modeli Enterprise Architect, podrobne v [KNIFE-022](https://knifes.nightjar.gift/sk/knifes/knife-022/).

## Best Practice

*(Zatiaľ z fázy návrhu; doplním z výroby.)*

1. **Prúdová bilancia pred nákupom.** Jedna tabuľka rozhodla o batérii, o C1 aj o nabíjacom prúde.
2. **Tlačidlo v batériovej vetve.** Nula v pokoji architektúrou, nie firmvérom – a platí aj po pridaní ESP32-S3 a mikrofónu.
3. **Záťaž spínať v zemi (low-side MOSFET).** 3,3 V z pinu otvorí logic-level MOSFET pri akomkoľvek napätí článku; pull-down na gate ho drží vypnutý pri štarte.
4. **Malé záťaže napájať priamo z pinu.** Mikrofón s 3 mA sa dá úplne vypnúť bez ďalšej súčiastky.
5. **Bezpečnosť ako vrstvy.** Chránený článok + tepelná poistka + obmedzený nabíjací prúd + hrubé steny – každá bariéra zvládne jednu chybu.
6. **Testovacie kolá viazané na nevratné operácie** (pred CNC, pred článkom, pred zatvorením), nie na kalendár.
7. **Generovať dosku aj kryt skriptom a overovať nezávisle.** Kontrola spojov a simulácia odhalili chyby, ktoré vizuálna kontrola nie (napr. delič EN vo v13L).
8. **Najprv odstrániť súčiastky, až potom hľadať lacnejšie;** lacnejší diel kompenzovať v obvode (C1, R1 ∥ R2, R_PROG).
9. **Zmrazený obrys dosky.** Od v4 sa nemení, takže kryt sa prispôsobuje len dielom okolo nej.
10. **Veľkosť podľa dostupného dreva.** Skript prepočíta vtáka pre ľubovoľný hranol; 60 × 120 mm dalo väčšieho vtáka a hrubšie steny.
11. **Spýtať sa obsluhy CNC skôr, než je model hotový.** Prídavky, zaoblenia a výber dreva zmenili model, nie výrobu.
12. **Cena aj dostupnosť do dokumentácie s dátumom** a každý krok ako KNIFE príspevok – história sa dá dohľadať.

## Bad Practice

*(Čo by som neurobil znova – dopĺňam z výroby.)*

- **Navrhnúť dosku okolo dielu bez kontroly zásob.** Tri zo štyroch prvých prekreslení dosky spôsobili zásoby obchodov, nie elektrotechnika.
- **Začať s doskou bez rozmeru tela** – tri iterácie na tvar (84 × 62 → 52 × 37 → 78,1 × 26,7 → 89,4 × 27,9 mm).
- **Pridať mikrokontrolér len na zapínanie.** Prehrávač hrá po zapnutí; na to stačí tlačidlo – mikrokontrolér má zmysel až pre novú funkciu (pískanie).
- **Nechať lacný nabíjací modul na 1 A** – 2 C na článku 500 mAh, ≈ 1,3 W tepla v zatvorenom dreve; správne je zmeniť R_PROG.
- **Simulovať bez SPICE modelov** – Fritzing spadol; prehodená polarita batérie v simulácii.
- **Nechať mikrofón napájaný, keď vták hrá** (v9–v12) – firmvér ho len ignoroval; v13 ho vypína.
- **Navrhnúť vtáka bez ohľadu na drevo** – prvý kryt počítal s doskami, ktoré sa v bežných obchodoch nedajú kúpiť.
- **Dokončiť model pred konzultáciou s obsluhou CNC** – prídavky a zaoblenia sa museli doplniť dodatočne.

## Troubleshooting

| Príznak | Pravdepodobná príčina | Riešenie |
|---|---|---|
| Po stlačení nič | článok vybitý / naopak; prerušená tepelná poistka F1; tlačidlo nespína | zmerať napätie článku a VSW pri stlačení; prechod F1 (po prehriatí trvalo prerušená → vymeniť) |
| ESP32-S3 nebeží (žiadny výpis) | chýba 3,3 V (U3, C3); v13L: EN pod 2,5 V alebo prepojka IN-OUT otvorená | zmerať 3,3 V a EN pri stlačení (≈ 3,0 V); spojiť IN-OUT |
| Beží, ale nerozpozná pískanie | mikrofón bez napájania (GPIO6), zlý pin MIC, tichý alebo krátky tón | zmerať MICPWR ≈ 3,2 V a OUT ≈ 1,25 V v kľude; pískať bližšie, dlhšie; upraviť `LEVEL`, `TONAL` |
| Spúšťa sa samo | stály tón v pásme (rúra, telefón) | známe obmedzenie; vyšší `HOLD`, neskôr CNN |
| Rozpozná, ale prehrávač nehrá | Q1 zle otočený (G–D–S), CTRL nedôjde na gate, súbor chýba | zmerať gate pri hraní (3,3 V) a drain (≈ 0 V); `/lelek.mp3` cez USB-C |
| Pri štarte hlási hlasový oznam | predvolené nastavenie modulu | raz `AT+PROMPT=OFF` (115200 Bd) |
| Hrá skreslene / ESP32-S3 sa resetuje | pokles napätia pri špičkách | skontrolovať C1 (polarita, poloha); nabiť článok |
| Tichý reproduktor | R1 ∥ R2 = 5 Ω uberie ≈ 4 dB; mriežka zanesená | ak reproduktor nehrká pri plnej hlasitosti, premostiť R1; prefúknuť mriežku |
| Nabíjačka sa hreje | R_PROG 1,2 kΩ (1 A) | vymeniť za 3,3 kΩ (0,36 A) |
| Polovice nedoliehajú | vyčnievajúca súčiastka alebo vodič; deliaca plocha nerovná | skúška na sucho; vodiče do kanálov; vývody ≤ 3,5 mm |
| Hlavica tlačidla sa zasekáva | lak v kanáli drieku, hlavica napuchla | prebrúsiť driek; lak mimo kanála |
| Článok alebo drevo pri batérii je teplé | **STOP** – odpojiť nabíjanie, vybrať článok von na nehorľavý podklad | článok zlikvidovať v zbere; skontrolovať F1, vodiče a izoláciu pred ďalším použitím |
| Fritzing spadne pri Simulate | diely bez SPICE modelu | pridať modely (dosky projektu ich majú) |

**Navigation:** [⬆️ Change Management](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
