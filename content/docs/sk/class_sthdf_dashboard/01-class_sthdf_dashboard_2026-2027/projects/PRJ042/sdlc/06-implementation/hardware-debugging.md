---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "9af171df-92ea-477c-aedb-93229af89ac5"
dao: "class_sthdf_dashboard"
title: "hardware debugging"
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

# KNIFE-019 – Zvukový hardvér NightJar: hľadanie chyby a prechod na micro:bit V2

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/knifes/knife-019/](https://knifes.nightjar.gift/sk/knifes/knife-019/)

> 📅 **2026-11-18** · stav: **hotové** · priorita: **vysoká** · ✍️ Aymeric

**Otázka:** modulárny zvukový prototyp s ESP32-S3 rozpoznal skutočné pískanie, potom mikrofón prestal dodávať použiteľný zvuk. Kde presne je chyba a stačí vymeniť jeden modul?

**Krátka odpoveď:**
- **Reťazec strojového učenia funguje:** rozpoznal skutočné pískanie, kým mikrofón ešte dodával platné dáta.
- **Chyba je v subsystéme snímania INMP441:** minimálny surový I²S test vrátil **0 / 512 nenulových vzoriek**, a to aj po prepojení, spájkovaní a oprave nesprávneho rezistora.
- **Širším problémom je samotný modulárny reťazec:** dve I²S rozhrania, niekoľko modulov a veľa ručne robených spojov, z ktorých každý je samostatným miestom možnej poruchy.
- **Zvuk prechádza na BBC micro:bit V2:** integrovaný mikrofón a reproduktor, asi **19 €** namiesto **25 €**. Prístup k spracovaniu signálu aj DS-CNN zostávajú.

## 1. Cieľ

Projekt NightJar pridáva existujúcemu vtákovi zvukovú interakciu v reálnom čase. Cieľové správanie:

```
Pískanie človeka → snímanie zvuku → rozpoznanie pískania → zvuková odpoveď NightJaru
```

Prvý prototyp používal modulárnu vstavanú zvukovú architektúru:

- **Seeed Studio XIAO ESP32-S3** ako výpočtová jednotka;
- MEMS mikrofón **INMP441** na digitálne snímanie zvuku;
- I²S zosilňovač triedy D **MAX98357A** pre zvukový výstup;
- externý reproduktor;
- tlačidlo NightJaru;
- breadboard, prepojovacie vodiče a napájacie spoje.

ESP32-S3 bol vybraný, lebo má dosť výpočtových prostriedkov na celý reťazec spracovania signálu a neurónovej siete. Pôvodná architektúra:

```
Pískanie človeka
      ↓
Mikrofón INMP441
      ↓ I²S
XIAO ESP32-S3
      ↓
Spracovanie signálu + DS-CNN
      ↓ I²S
MAX98357A
      ↓
Reproduktor
```

## 2. Návrh hardvéru

Hardvérová architektúra bola najprv namodelovaná vo Fritzingu a potom postavená na breadboarde.

### Vstupná cesta

```
Zvuk → INMP441 → (I²S) → ESP32-S3
```

INMP441 je digitálny MEMS mikrofón: analógovo-digitálny prevod prebieha v ňom a vzorky idú do ESP32 cez I²S. Jeho piny:

| Pin | Funkcia |
|---|---|
| VDD | napájanie |
| GND | zem |
| SCK / BCLK | bitové hodiny I²S |
| WS / LRCLK | hodiny výberu slova |
| SD | digitálne zvukové dáta |
| L/R | výber kanála |

Zapojenie použité pri samostatných testoch mikrofónu:

| INMP441 | XIAO ESP32-S3 |
|---|---|
| VDD | 3V3 |
| GND | GND |
| SCK | D0 / GPIO1 |
| WS | D1 / GPIO2 |
| SD | D3 / GPIO4 |
| L/R | GND |

### Výstupná cesta

```
ESP32-S3 → (I²S) → MAX98357A → Reproduktor
```

MAX98357A prijíma digitálny zvukový tok z ESP32 a budí reproduktor. Celý systém teda stál na niekoľkých nezávislých moduloch a **dvoch digitálnych zvukových rozhraniach**.

## 3. Prvotné overenie funkčnosti

Prototyp sa najprv dostal do funkčného stavu. Počas niekoľkých testovacích sedení INMP441 dodával platné zvukové dáta a celý reťazec rozpoznávania pískania bežal na skutočnom vstupe:

```
Skutočné pískanie človeka
      ↓
INMP441
      ↓
Zvukové vzorky v ESP32
      ↓
Predspracovanie signálu
      ↓
Natrénovaný klasifikátor
      ↓
Pískanie rozpoznané
```

Prototyp úspešne rozpoznal skutočné pískanie, takže reťazec spracovania signálu a strojového učenia dokáže pracovať so skutočným vstupom z mikrofónu. Problémy, ktoré nasledovali, pramenili zo spoľahlivosti subsystému snímania. Schopnosť klasifikátora rozpoznať pískanie nebola nikdy spochybnená.

## 4. Postupná nestabilita

Po prvých úspešných testoch bol mikrofón čoraz nestabilnejší. Systém striedal:

- platné snímanie zvuku;
- prerušované snímanie;
- nepoužiteľné snímanie;
- úplnú stratu zmysluplných dát z mikrofónu.

V tomto období sa urobilo niekoľko prepojení a úprav hardvéru:

- **Mechanicky nestabilné spoje.** Niektoré spoje okolo INMP441 a MAX98357A boli na breadboarde uvoľnené; pohnutie modulom alebo vodičom mohlo prerušiť kontakt. Viaceré spoje bolo treba **prispájkovať**, aby bol elektrický aj mechanický kontakt stabilný. Pribudol tým krok integrácie a sťažila sa úprava či výmena jednotlivých modulov.
- **Nesprávny rezistor.** Namiesto zamýšľaných **10 kΩ** bol osadený rezistor **10 Ω**. Výsledný nadmerný prúd ho poškodil a bol nahradený správnou hodnotou. **Problém s mikrofónom po oprave pretrval**, preto je to zaznamenané ako incident pri prototypovaní. Nebola to hlavná príčina.

## 5. Postup diagnostiky

Keď sa správanie stalo nestabilným, testovanie celej aplikácie NightJar prestalo byť efektívnou diagnostikou. Celý systém má veľa vzájomne pôsobiacich blokov:

- obsluha tlačidla;
- snímanie mikrofónu;
- nastavenie I²S;
- predspracovanie;
- inferencia neurónovej siete;
- generovanie zvuku;
- ovládanie zosilňovača.

Ladenie sa preto preorganizovalo okolo **izolácie chyby**: systém sa rozdelil na nezávislé subsystémy a každá podozrivá príčina dostala minimálny test, ktorý zužuje oblasť chyby.

```
Celý systém NightJar
          ↓
Izolácia subsystémov
          ↓
├── ESP32 + tlačidlo
├── ESP32 + mikrofón
└── ESP32 + zosilňovač + reproduktor
```

## 6. Zhrnutie diagnostiky

| Podozrivá príčina | Vykonaný test | Pozorovanie | Stav |
|---|---|---|---|
| Porucha ESP32 | Test GPIO / tlačidla a beh firmvéru | Riadiaca jednotka fungovala správne | ❌ Vylúčené |
| Reťazec strojového učenia | Testy so skutočným pískaním počas platného snímania | Úspešné rozpoznanie pískania | ✅ Overené |
| Nesprávna hodnota rezistora | Nájdená súčiastka 10 Ω nahradená 10 kΩ | Problém s mikrofónom pretrval | Nie hlavná príčina |
| Nestabilné spoje modulov | Spoje mikrofónu / zosilňovača stabilizované a podľa potreby prispájkované | Problém so snímaním pretrval | Nie hlavná príčina |
| Breadboard / prepojovacie vodiče | Obvod prestavaný a zjednodušený | Porucha pretrvala | Nepravdepodobná hlavná príčina |
| Rušenie celou aplikáciou | Minimálny program na surové I²S snímanie | Žiadne použiteľné vzorky | Porucha je pred ML |
| Subsystém snímania INMP441 | Samostatný test mikrofónu | Surový buffer zostal nulový | ⚠️ Hlavná zostávajúca oblasť chyby |

Každý test odstránil hodnoverné zdroje poruchy, až zostal iba subsystém mikrofónu.

## 7. Overenie riadiacej jednotky

Tlačidlo NightJaru sa testovalo samostatne, bez zvukového reťazca. ESP32 zachytil každú zmenu stavu tlačidla a firmvér bežal normálne ďalej. To potvrdzuje:

- ESP32-S3;
- nahrávanie firmvéru;
- vstup GPIO;
- ladenie cez sériovú linku;
- základný beh programu.

Riadiaca jednotka teda za stratu snímania zvuku nemohla.

## 8. Samostatný test mikrofónu

INMP441 bol potom izolovaný: zosilňovač, reproduktor, klasifikátor aj správanie NightJaru boli odstránené. Minimálny program:

1. inicializuje rozhranie I²S;
2. nasníma blok vzoriek z mikrofónu;
3. skontroluje surové hodnoty vzoriek;
4. vypočíta RMS;
5. vypočíta špičkovú amplitúdu;
6. spočíta nenulové vzorky.

Diagnostický reťazec sa zredukoval na nasledujúci, bez akéhokoľvek spracovania neurónovou sieťou:

```
Zvuk človeka → INMP441 → I²S → snímací buffer ESP32
```

## 9. Výsledok surového snímania

Pri posledných testoch mikrofónu dávalo rozprávanie aj pískanie priamo do mikrofónu výsledky zodpovedajúce:

```
RMS       = 0
PEAK      = 0
NONZERO   = 0 / 512

RAW:
0, 0, 0, 0, 0, 0, ...
```

Subsystém snímania nedával zhoršený signál. Nedával **vôbec žiadny použiteľný digitálny zvuk**. Porucha teda nastáva pred všetkými týmito krokmi:

- výpočet STFT;
- Mel filtrovanie;
- normalizácia;
- inferencia neurónovej siete;
- prahovanie detekcie.

To vylučuje reťazec strojového učenia ako príčinu súčasnej poruchy.

## 10. Overenie breadboardu, zapojenia a mechanických spojov

Kontakty breadboardu a prepojovacie vodiče boli stále možnými príčinami, preto sa skontrolovali zvlášť. Obvod mikrofónu sa prestaval bez zosilňovača a reproduktora a preverilo sa:

- 3,3 V napájanie;
- spoločná zem;
- linka bitových hodín;
- linka výberu slova;
- dátová linka I²S;
- výber kanála L/R;
- priradenie GPIO na ESP32;
- či nastavenie firmvéru zodpovedá fyzickému zapojeniu.

Prepojovacie vodiče a spoje na breadboarde sa počas testovania vymieňali. Kde uvoľnené kontakty nedávali spoľahlivú vodivosť, spoje mikrofónu a zosilňovača sa pred ďalším testovaním prispájkovali.

**Porucha snímania pretrvala po všetkých týchto zmenách.** Prestavanie vonkajších spojov ani ich mechanické stabilizovanie mikrofón neoživilo.

## 11. Lokalizácia poruchy

Vyšetrovanie prešlo touto postupnosťou:

```
Funkčný mikrofón
        ↓
Úspešné rozpoznanie skutočného pískania
        ↓
Prerušované snímanie
        ↓
Čoraz nestabilnejšie správanie
        ↓
Mechanické spoje stabilizované / prispájkované
        ↓
Strata použiteľného zvuku
        ↓
Samostatný surový I²S test
        ↓
0 / 512 nenulových vzoriek
        ↓
Prepojenie / overenie breadboardu
        ↓
Bez obnovy
```

Na konci vyšetrovania:

- ESP32 bol stále funkčný;
- klasifikátor už bol overený na skutočnom vstupe z mikrofónu;
- chyba s rezistorom bola opravená;
- nestabilné mechanické spoje boli stabilizované;
- obvod bol zjednodušený;
- vonkajšie zapojenie bolo skontrolované a prestavané;
- surové snímanie mikrofónu stále nedávalo použiteľný signál.

Zostávajúcou oblasťou chyby je **subsystém snímania INMP441 a jeho bezprostredné rozhranie**. Presný vnútorný mechanizmus poruchy sa nepodarilo určiť. Prevádzkový záver:

> Subsystém INMP441 už neposkytoval spoľahlivé snímanie zvuku.

## 12. Prehodnotenie architektúry

Výmena modulu mikrofónu by mohla pôvodný prototyp obnoviť. Fáza ladenia však odhalila aj širší problém na úrovni systému. Pôvodná architektúra potrebovala:

```
INMP441
   + vstupné rozhranie I²S
   + ESP32-S3
   + výstupné rozhranie I²S
   + MAX98357A
   + externý reproduktor
   + viaceré spoje na breadboarde / spájkované spoje
```

Každý ďalší modul priniesol:

- ďalšie fyzické rozhranie;
- ďalšiu závislosť v nastavení;
- ďalšie miesto montáže;
- ďalší možný zdroj odchýlok hardvéru;
- ďalší spôsob poruchy na diagnostiku;
- viac mechanického stabilizovania alebo spájkovania.

Architektúra už prešla stavmi **funkčná → prerušovaná → nespoľahlivá → nefunkčná**. Otázka už nebola iba to, aký mikrofón kúpiť nabudúce:

> Ako urobiť zvukovú architektúru NightJaru reprodukovateľnejšou a menej závislou od viacerých vonkajších rozhraní?

## 13. Prechod na BBC micro&#58;bit V2

Vybranou náhradnou platformou je **BBC micro:bit V2**. Integruje:

- mikrokontrolér;
- MEMS mikrofón;
- elektroniku na snímanie z mikrofónu;
- zvukový výstup;
- integrovaný reproduktor;
- programovateľné GPIO;
- funkcie správy napájania.

| Predtým: modulárny ESP32-S3 | Potom: BBC micro:bit V2 |
|---|---|
| Pískanie človeka | Pískanie človeka |
| ↓ INMP441 | ↓ integrovaný mikrofón micro:bitu |
| ↓ I²S | ↓ spracovanie signálu |
| ↓ ESP32-S3 | ↓ rozpoznanie pískania |
| ↓ I²S | ↓ integrovaný reproduktor micro:bitu |
| ↓ MAX98357A | |
| ↓ externý reproduktor | |

Výrazne sa tým znižuje počet nezávislých zvukových rozhraní a vonkajších modulov.

## 🎬 Video – aktualizácia vtáka (micro:bit)

<iframe
  src="https://www.youtube-nocookie.com/embed/BzwhceRgwt4"
  width="100%"
  height="480"
  title="Aktualizácia vtáka (micro:bit)"
  loading="lazy"
  allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture; web-share"
  allowFullScreen
/>

[Pozrieť na YouTube: Aktualizácia vtáka (micro:bit)](https://www.youtube.com/watch?v=BzwhceRgwt4)

## 14. Porovnanie nákladov

| Architektúra | Približná cena elektroniky |
|---|---|
| ESP32-S3 + INMP441 + MAX98357A + reproduktor | 25 € |
| BBC micro:bit V2 | 19 € |

Prechod znižuje:

- priamu cenu súčiastok;
- počet súčiastok;
- zložitosť zapojenia;
- variabilitu montáže;
- počet nezávislých miest poruchy;
- námahu pri integrácii.

Systém je robustnejší, reprodukovateľnejší a spoľahlivejšie sa integruje, a stojí menej.

## 15. Dopad na reťazec strojového učenia

Prechod hardvéru nespochybňuje predchádzajúcu prácu na spracovaní signálu: klasifikátor už rozpoznával skutočné pískanie vždy, keď mikrofón dodával platné dáta. Všeobecný reťazec zostáva:

```
Zvuk → model snímania → STFT → Mel reprezentácia → DS-CNN → pravdepodobnosť pískania
```

Mení sa **doména snímania**. Predchádzajúci trénovací reťazec simuloval snímací reťazec založený na INMP441, kým micro:bit V2 má iný mikrofón a vstupnú časť. Ďalšia fáza vývoja:

```
Parametre mikrofónu micro:bitu
        ↓
Simulácia snímania micro:bitu
        ↓
Transformácia datasetu
        ↓
Extrakcia príznakov
        ↓
Trénovanie / validácia / testovanie
```

Architektúra neurónovej siete zostáva taká, aká je, pokiaľ si merania alebo obmedzenia nasadenia neskôr nevyžiadajú zmenu.

## 16. Inžiniersky výsledok

Prvá hardvérová iterácia priniesla dva odlišné výsledky:

1. **Úspešné overenie funkčnosti:** skutočné pískanie → skutočné snímanie mikrofónom → vstavané spracovanie → úspešné rozpoznanie.
2. **Dôkaz, že modulárna snímacia architektúra nebola dostatočne spoľahlivá.**

Celá cesta vývoja:

```
Návrh vo Fritzingu
      ↓
Modulárny prototyp s ESP32
      ↓
Funkčné snímanie mikrofónom
      ↓
Úspešné rozpoznanie skutočného pískania
      ↓
Prerušované správanie mikrofónu
      ↓
Problémy s mechanickými spojmi
      ↓
Prispájkovanie spojov mikrofónu / zosilňovača
      ↓
Postupná strata snímania
      ↓
Izolácia subsystémov
      ↓
Surový I²S test mikrofónu
      ↓
0 / 512 nenulových vzoriek
      ↓
Overenie breadboardu a zapojenia
      ↓
Pretrvávajúca porucha snímania
      ↓
Oblasť chyby zúžená na subsystém mikrofónu
      ↓
Prehodnotenie architektúry na úrovni systému
      ↓
Prechod na BBC micro:bit V2
```

Ladenie zúžilo oblasť chyby z celého systému NightJar na subsystém snímania mikrofónu. Namiesto ďalšieho dolaďovania nespoľahlivého modulárneho reťazca sa architektúra prepracovala okolo integrovanejšej a reprodukovateľnejšej platformy. Prechod zachováva overený prístup k spracovaniu signálu a znižuje zložitosť hardvéru aj neistotu pri integrácii.

Ďalší KNIFE príspevok dokumentuje, ako sa simulácia snímania zvuku a trénovací reťazec prispôsobujú micro:bitu V2.

**Navigation:** [⬆️ Implementation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
