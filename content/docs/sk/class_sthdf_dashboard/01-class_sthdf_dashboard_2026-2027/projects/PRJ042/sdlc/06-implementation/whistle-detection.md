---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "023d759b-86b0-45e5-aa3a-49472f1d0f65"
dao: "class_sthdf_dashboard"
title: "whistle detection"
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
sidebar_position: 2
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# KNIFE-020 – Reťazec rozpoznávania pískania pre micro:bit V2

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/knifes/knife-020/](https://knifes.nightjar.gift/sk/knifes/knife-020/)

> 📅 **2026-11-17** · stav: **hotové** (reťazec na PC overený, nasadenie na zariadenie čaká) · priorita: **vysoká** · ✍️ Aymeric

**Otázka:** zvukový hardvér prešiel z ESP32-S3 + INMP441 na BBC micro:bit V2 ([KNIFE-019](https://knifes.nightjar.gift/sk/knifes/knife-019/)). Dá sa detektor pískania prispôsobiť novému mikrofónu a vtesnať do 128 KiB RAM bez straty presnosti?

**Krátka odpoveď:**
- **Áno, zatiaľ na PC.** Model je natrénovaný, zvuková vstupná časť je overená a sieť bola prepracovaná tak, aby sa zmestila do prostriedkov micro:bitu.
- **DS-CNN V4:** 46,9 k parametrov, 2,33 M MAC, asi 54 KiB ako INT8 model a asi 38 KiB špičkových aktivácií. Dosahuje vyváženú presnosť na validácii **0,99 na čistých dátach / 1,00 na simulovanom micro:bite**.
- **Rozpoznávanie v reálnom čase funguje z mikrofónu PC** pri prahu 0,97.
- **Zostáva vstavané nasadenie:** INT8 kvantizácia, CMSIS-DSP / CMSIS-NN a merania na skutočnej doske. Samotný návrh modelu je hotový.

Súčasný reťazec:

```
zvuk z mikrofónu
→ 16 kHz mono signál
→ 2 s aktívne okno
→ STFT
→ 64-pásmová log-Mel reprezentácia
→ kompaktná DS-CNN
→ P(Pískanie)
→ rozhodovací prah
```

Zostávajúca práca:

```
PyTorch V4
→ INT8 kvantizácia
→ vstupná časť v CMSIS-DSP
→ inferencia v CMSIS-NN
→ snímanie mikrofónu micro:bitu
→ odpoveď z reproduktora
→ overenie na zariadení
```

## Prečo bola V4 potrebná

Predchádzajúci klasifikátor V3 bol vyvinutý pre architektúru ESP32-S3 + INMP441. Klasifikoval veľmi dobre, no hardvér sa neskôr zmenil na BBC micro:bit V2, aby sa znížili:

- počet súčiastok;
- zapojenie;
- neistota pri integrácii;
- mechanické miesta porúch;
- celková cena.

micro:bit V2 poskytuje:

| Vlastnosť | Hodnota |
|---|---|
| SoC | Nordic nRF52833 |
| CPU | 64 MHz Cortex-M4F |
| Flash | 512 kB |
| RAM | 128 kB |
| Mikrofón | integrovaný analógový MEMS (Knowles SPU0410LR5H-QB-7) |
| Reproduktor | integrovaný |

Parametre mikrofónu od výrobcu použité v modeli snímania:

| Parameter | Hodnota |
|---|---|
| Menovitá citlivosť | −38 dBV/Pa |
| Tolerancia citlivosti | ±3 dB |
| Typický odstup signálu od šumu | 63 dB(A) |
| Akustický bod preťaženia | 118 dB SPL |
| Výstupná impedancia | ≤ 400 Ω |

Zmena hardvéru si vyžiadala dve samostatné úpravy:

1. nahradiť model snímania INMP441 modelom micro:bitu V2;
2. prepracovať DS-CNN tak, aby sa jej medzivýsledky (aktivácie) bezpečne zmestili do RAM micro:bitu.

## Dataset

V4 ponecháva tú istú podmnožinu **MLEnd Hums & Whistles** ako predchádzajúce experimenty: **1 064 nahrávok** od **37 interpretov** v dvoch triedach, **Hum** (bzučanie) a **Whistle** (pískanie).

Rozdelenie je **nezávislé od hovoriaceho**: každá osoba patrí iba do jednej z množín trénovacej, validačnej alebo testovacej. To je zásadné. Náhodné rozdelenie po súboroch by mohlo dať nahrávky tej istej osoby do trénovacích aj testovacích dát a priniesť nereálne optimistický odhad zovšeobecnenia.

| Množina | Vzorky | Interpreti | Hum | Whistle |
|---|---:|---:|---:|---:|
| Trénovacia | 711 | 25 | 521 | 190 |
| Validačná | 144 | 5 | 106 | 38 |
| Testovacia | 209 | 7 | 153 | 56 |
| **Spolu** | **1 064** | **37** | **780** | **284** |

Zoznamy rozdelenia sú zmrazené ako:

```
data/splits/train.csv
data/splits/validation.csv
data/splits/test.csv
data/splits/split_summary.json
```

Každá množina dostane aj SHA-256 hash, takže presné rozdelenie sa dá neskôr zopakovať.

## Príprava zvuku

Každá nahrávka sa najprv prevedie do deterministického vstupného formátu:

```
zvukový súbor
→ mono
→ prevzorkovanie na 16 kHz
→ výber 2 s aktívneho úseku
→ presne 32 000 vzoriek
```

- **Krátke nahrávky** sa na konci doplnia nulami.
- **Dlhšie nahrávky:** kandidátske 2 s okná sa vyhodnocujú každých **250 ms**.
  - Pri validácii a testovaní sa deterministicky vyberie okno s najvyššou energiou.
  - Pri trénovaní sa vyberie jedno okno z piatich kandidátov s najvyššou energiou.

Pri trénovaní to prináša určitú časovú variabilitu a vyhodnocovanie zostáva reprodukovateľné.

## Vstupná časť log-Mel

CNN nespracúva surový zvuk. Každý 2 s priebeh sa premení na časovo-frekvenčnú reprezentáciu:

```
16 kHz mono zvuk
→ 32 000 vzoriek
→ Hannovo okno
→ STFT
→ výkonové spektrum
→ 64 Mel filtrov
→ logaritmická stupnica v dB
→ normalizácia
→ tenzor 1 × 64 × 201
```

Zmrazená konfigurácia:

| Parameter | Hodnota |
|---|---|
| Vzorkovacia frekvencia | 16 000 Hz |
| Dĺžka úseku | 2,0 s |
| Vzorky | 32 000 |
| Veľkosť FFT | 512 |
| Posun (hop) | 160 |
| Interval FFT | 10 ms |
| Mel pásma | 64 |
| Minimálna frekvencia | 100 Hz |
| Maximálna frekvencia | 8 000 Hz |
| Dynamický rozsah | 80 dB |
| Výstup | 1 × 64 × 201 |

Kroky:

1. **FFT:** 512-bodová reálna FFT dáva **257** neredundantných frekvenčných binov.
2. **Výkon:** výkonové spektrum je |X[k]|².
3. **Mel:** banka filtrov zredukuje 257 binov na 64 percepčne rozložených pásiem.
4. **dB:** výkon sa prevedie na dB vzhľadom na najsilnejší bod spektrogramu. Maximálna energia je 0 dB a najnižšia ponechaná hodnota je −80 dB.
5. **Normalizácia:** hodnoty sa mapujú na [−1, +1] podľa `normalized = dB / 40 + 1`:

| dB | Normalizované |
|---:|---:|
| −80 dB | −1 |
| −40 dB | 0 |
| 0 dB | +1 |

Vstup klasifikátora je teda **1 × 64 × 201**: 1 vstupný kanál, 64 Mel frekvenčných pásiem a 201 časových rámcov.

## Reprodukovateľnosť vstupnej časti

Pre V4 bola vstupná časť prepísaná explicitne namiesto jediného vysokoúrovňového volania Librosa. Implementácia odkrýva každý z týchto krokov:

- Hannovo okno;
- banku Mel filtrov;
- rámcovanie STFT;
- výpočet výkonu;
- prevod na dB;
- normalizáciu.

Je to dôležité, lebo presne tieto konštanty sa neskôr exportujú do firmvéru micro:bitu.

Explicitná implementácia bola numericky porovnaná s pôvodnou referenciou v Librosa:

| Metrika | Rozdiel |
|---|---|
| Maximálna absolútna chyba | ≈ 1,6 × 10⁻⁵ |
| Priemerná absolútna chyba | ≈ 8,5 × 10⁻⁷ |

Pre túto aplikáciu sú obe numericky rovnocenné. Zároveň to pripravuje pôdu pre testy so zlatými vektormi medzi Pythonom a C/C++.

## Model snímania micro&#58;bitu V2

Trénovanie priamo na čistých nahrávkach MLEnd by predpokladalo, že budúci mikrofón sa správa presne ako zariadenia, na ktoré bol dataset nahraný. Namiesto toho V4 pridáva pred Mel vstupnú časť ľahkú simuláciu snímacieho reťazca micro:bitu V2.

Model zámerne oddeľuje tri druhy parametrov:

- parametre od výrobcu;
- odvodené parametre obvodu;
- augmentáciu robustnosti iba pre trénovanie.

### Odozva mikrofónu podľa výrobcu

Mikrofón je modelovaný približnou odozvou SPU0410LR5H-QB-7 vo voľnom poli. V prevažnej časti užitočného rozsahu pískania je takmer plochá:

- malý útlm okolo 100 Hz;
- približne plochá okolo 1–3 kHz;
- mierny nárast smerom k vyšším frekvenciám.

Tieto hodnoty aproximujú krivku výrobcu. **Nie sú** kalibračným meraním skutočnej krabičky NightJaru.

### Aproximácia analógovej hornej priepusti

Schéma micro:bitu používa **33 kΩ**, **1 kΩ** a väzobný kondenzátor **1 µF**. Ekvivalentný predpäťový odpor:

```
Rbias = 33 kΩ || 1 kΩ ≈ 970.6 Ω
```

S výstupnou impedanciou mikrofónu medzi asi 0 Ω a uvádzaným maximom 400 Ω dáva aproximácia AC väzby prvého rádu `fc = 1 / (2πRC)`:

```
fc ≈ 116.12 – 163.98 Hz
```

Tento zlom je odvodený z obvodu. Nie je to ľubovoľná pevná hodnota. Po integrácii firmvéru bude aj tak potrebné meranie na skutočnej doske.

### Náhodné variácie domény pri trénovaní

Počas trénovania simulovaný kanál mení citlivosť mikrofónu, odchýlku frekvenčnej odozvy, relatívny šum, orezanie, kvantizáciu a zlom analógovej hornej priepusti.

| Parameter | Menovité trénovanie | Záťažový test |
|---|---|---|
| Citlivosť | ±3 dB | |
| Kolísanie odozvy | ±1 dB | |
| Relatívny SNR | 45–63 dB | 35–50 dB |
| Pravdepodobnosť orezania | 5 % | 15 % |
| Efektívna kvantizácia | ~12 bitov | |

Rozdelenia SNR a orezania sú **augmentácie robustnosti, nie parametre výrobcu**. Dataset nemá kalibrované úrovne akustického tlaku, takže chápať to ako fyzikálne presnú simuláciu vlastného šumu by bolo nesprávne.

## Prečo sa DS-CNN V3 nedala jednoducho znova použiť

Predchádzajúca architektúra V3:

```
Input 1 × 64 × 201
→ Conv 1 → 32
→ DS 32 → 64
→ DS 64 → 128
→ DS 128 → 192
→ DS 192 → 256
→ DS 256 → 256
→ Global Average Pooling
→ Linear 256 → 2
```

Mala **160 066** trénovateľných parametrov: asi 625 KiB váh vo FP32 alebo 156 KiB v INT8.

Počet parametrov nebol hlavný problém. Prvá aktivácia po úvodnej konvolúcii mala asi:

```
32 × 32 × 101 = 103 424 hodnôt ≈ 101 KiB v INT8
```

micro:bit V2 má **iba 128 KiB RAM celkovo**. Takmer nič by nezostalo pre:

- runtime;
- zásobník;
- buffery mikrofónu;
- pracovné priestory FFT;
- Mel príznaky;
- pomocnú pamäť CMSIS-NN.

Architektúra sa preto pred nasadením musela zmeniť.

## DS-CNN V4 vyvážená pre micro&#58;bit

V4 si zachováva solídnu sieť a pritom drží na uzde najväčšiu aktiváciu:

```
Input 1 × 64 × 201
→ 5 × 5 Conv   1 → 16    stride (2, 4)
→ DS block    16 → 32    stride (2, 2)
→ DS block    32 → 64    stride (2, 2)
→ DS block    64 → 96    stride (2, 2)
→ DS block    96 → 128
→ DS block   128 → 160
→ Global Average Pooling
→ Dropout 0.20
→ Linear     160 → 2
→ NotWhistle / Whistle
```

Väčší časový krok (stride) v prvej vrstve je zámerný. Namiesto starej aktivácie 32 × 32 × 101 V4 vytvára:

```
16 × 32 × 51 = 26 112 hodnôt ≈ 25,5 KiB INT8
```

To ponecháva oveľa väčšiu pamäťovú rezervu bez toho, aby bol klasifikátor príliš malý.

## Audit vstavaných prostriedkov

Projekt V4 obsahuje automatický audit nasadenia. Nameraná architektúra:

| Metrika | Hodnota | Približne |
|---|---:|---:|
| Trénovateľné parametre | 46 882 | 46,9 k |
| MAC / inferencia | 2 331 072 | 2,33 M |
| INT8 váhy konvolúcií | 45 216 B | 44,2 KiB |
| Odhadovaný INT8 blob modelu | 55 224 B | 53,9 KiB |
| Špičková dvojica INT8 tenzorov | 38 976 B | 38,1 KiB |
| Rezervovaná pomocná pamäť | 12 288 B | 12 KiB |
| Odhadovaná pracovná pamäť (tenzory + pomocná) | 51 264 B | 50,1 KiB |

Projekt vynucuje tieto návrhové brány a **všetky súčasné kontroly V4 prechádzajú**:

| Brána | Limit | V4 |
|---|---|---|
| INT8 blob modelu | < 64 KiB | 53,9 KiB ✅ |
| Špičková dvojica tenzorov | < 48 KiB | 38,1 KiB ✅ |
| MAC | < 3 milióny | 2,33 M ✅ |
| Pracovná pamäť | < 128 KiB | 50,1 KiB ✅ |

Tieto čísla sú inžinierske odhady pred nasadením. Konečné schválenie pamäte si ešte vyžaduje mapu linkera skompilovaného firmvéru a meranie pamäte za behu na micro:bite.

## Konfigurácia trénovania

| Nastavenie | Hodnota |
|---|---|
| Optimalizátor | AdamW |
| Veľkosť dávky | 64 |
| Maximum epoch | 30 |
| Počiatočná rýchlosť učenia | 1e-3 |
| Útlm váh (weight decay) | 2e-4 |
| Vyhladzovanie označení | 0,02 |
| Orezanie gradientu | 5,0 |
| Dropout | 0,20 |
| Náhodné semienko | 42 |
| Augmentácia micro:bit | 80 % trénovacích príkladov |
| Trpezlivosť predčasného zastavenia | 8 epoch |

Zmiešaná presnosť sa zapne, keď je k dispozícii CUDA. Váhy tried sa počítajú automaticky z trénovacieho zoznamu, aby sa vyrovnala nerovnováha Hum / Whistle.

## Výber modelu

Každá epocha sa vyhodnocuje v dvoch doménach:

```
Čistá validácia:
pôvodný validačný priebeh → log-Mel vstupná časť → klasifikátor

Menovitá validácia micro:bit:
pôvodný validačný priebeh → deterministický model snímania micro:bitu → log-Mel vstupná časť → klasifikátor
```

Skóre pre výber kontrolného bodu:

```
skóre výberu = 0,5 × vyvážená presnosť na čistých dátach + 0,5 × vyvážená presnosť na micro:bite
```

Tým sa model nevyberá iba podľa výkonu na čistých dátach ani iba podľa simulovanej hardvérovej domény.

## Výsledok trénovania

Trénovanie sa automaticky zastavilo po 8 epochách bez zlepšenia na validácii, v **epoche 19**. Najlepší kontrolný bod dosiahol:

| Metrika | Hodnota |
|---|---:|
| Vyvážená presnosť na čistej validácii | 0,9906 |
| Vyvážená presnosť na validácii micro:bit | 1,0000 |
| Skóre výberu | 0,995283 |
| Kalibrovaný prah pískania | ≈ 0,953 |

Kontrolný bod je uložený ako `models/best_model_v4_microbit.pt`.

Je to povzbudivé: zmenšená vstavaná architektúra si zachovala približne rovnaký výkon na validácii ako oveľa väčšia V3. **Nejde** však o striktné porovnanie V3 s V4, lebo rozdelenie na trénovaciu/validačnú/testovaciu množinu sa mierne zmenilo.

## Vyhodnotenie na odloženej testovacej množine

Testovacia množina V4 má **209 nahrávok** (153 Hum, 56 Whistle) od **7 úplne nevidených interpretov**.

:::note
Konečné testovacie metriky V4 zámerne ešte nie sú uvedené. Musia sa vytvoriť zo zmrazeného kontrolného bodu príkazom `python -m src.evaluate` predtým, než sa tento KNIFE príspevok dokončí.
:::

Konečná tabuľka bude obsahovať presnosť, vyváženú presnosť, makro-F1, falošne pozitívne a falošne negatívne výsledky, každé na čistom teste, menovitom teste micro:bit a záťažovom teste micro:bit. Oddelením sa zabráni tomu, aby sa výsledky z validácie prezentovali ako výkon na teste.

## Test so skutočným mikrofónom

Natrénovaný model V4 bežal aj v reálnom čase z mikrofónu PC:

```
mikrofón PC
→ natívny tok vzoriek
→ prevzorkovanie na 16 kHz
→ posuvné 2 s okno
→ log-Mel vstupná časť
→ DS-CNN V4
→ P(Pískanie)
```

Model beží opakovane na posuvnom okne namiesto toho, aby zakaždým čakal na novú nezávislú 2 s nahrávku.

Prvý živý test ukázal, že tónový hluk počítača dokázal posunúť istotu pískania nad automaticky kalibrovaný prah. Pre živý experiment na PC bol prah za behu zvýšený na **0,97**. S týmto prahom rozpoznávanie skutočného pískania pri ručnom teste fungovalo správne.

0,97 je empirický pracovný bod pre mikrofón PC. Ešte to nie je konečný prah NightJaru, ten sa musí kalibrovať so skutočným mikrofónom micro:bitu a krabičkou.

## Dôležité obmedzenie: Hum nie je každý zvuk okrem pískania

Zdrojový dataset obsahuje iba **Hum** a **Whistle**. V4 interne považuje Hum za negatívnu triedu, **NotWhistle**, no trénovacia množina zatiaľ neobsahuje reprezentatívnu vzorku:

- reči;
- hluku klávesnice;
- hluku ventilátora;
- hluku pri manipulácii;
- ruchu miestnosti;
- hudby;
- ticha;
- spätnej väzby z reproduktora NightJaru.

Živý test na PC už ukazuje, prečo na tom záleží: tónový hluk z okolia môže vyzerať viac ako pískanie než nahrávka bzučania.

Pri nasadení existujú dve vzájomne sa dopĺňajúce ochrany:

1. konzervatívny prah pravdepodobnosti;
2. skutočné negatívne príklady z prostredia, pridané, ak testovanie v teréne ukáže výrazné falošné spustenia.

Dá sa pridať aj pravidlo časového potvrdenia:

```
vysoká P(Pískanie) vo viacerých po sebe idúcich oknách → potvrdené pískanie
```

Toto treba vyhodnotiť, keď bude fungovať skutočná cesta snímania na micro:bite.

## Overenie softvéru

Pred trénovaním celý Python reťazec V4 prešiel:

- testom determinizmu kanála micro:bit;
- testom spiatočného spracovania datasetu;
- testom tvaru / rovnocennosti vstupnej časti;
- testom dopredného priechodu / auditu modelu;
- dymovým testom trénovania.

Výsledok: **4 základné testy prešli**.

Samotest kanála vypísal:

```
input samples      32000
sample rate        16000 Hz
derived HP range   116.12 – 163.98 Hz
deterministic      True
finite             True
```

Celá vstupná časť vypísala:

```
waveform           (32000,)
simulated channel  (32000,)
CNN tensor         (1, 64, 201)
range              [-1, 1]
finite             True
```

To potvrdzuje, že referenčná implementácia na PC je vnútorne konzistentná.

## Čo je teraz overené

| ✅ Overené | ⏳ Ešte treba overiť na hardvéri |
|---|---|
| spracovanie datasetu MLEnd | skutočný priebeh z mikrofónu micro:bitu |
| rozdelenie nezávislé od hovoriaceho | skutočné škálovanie signálu vo vstavanom systéme |
| načítanie zvuku | zhoda vstupnej časti Python ↔ C++ |
| prevzorkovanie | presnosť INT8 modelu |
| výber aktívneho okna | latencia inferencie CMSIS-NN |
| STFT | skutočné využitie RAM |
| banka Mel filtrov | skutočné využitie flash pamäte |
| prevod na dB | falošné spustenia za hodinu |
| normalizácia | správanie pri spätnej väzbe z reproduktora |
| aproximácia kanála micro:bitu V2 | akustické vplyvy drevenej krabičky |
| architektúra DS-CNN | |
| audit prostriedkov | |
| trénovanie | |
| výber kontrolného bodu | |
| kalibrácia prahu | |
| živá inferencia na PC | |

## Ďalší krok nasadenia

Návrh strojového učenia je teraz dosť stabilný na prechod k vstavanej implementácii:

```
best_model_v4_microbit.pt
→ zlúčiť BatchNorm
→ kvantizovať sieť na INT8
→ porovnať predikcie FP32 a INT8
→ exportovať: váhy, biasy, kvantizačné mierky,
          Hannovo okno, koeficienty Mel filtrov, zlaté vektory
→ implementovať 16 kHz snímanie mikrofónu na micro:bite
→ CMSIS-DSP: Hann, RFFT, výkon, Mel, log, normalizácia
→ CMSIS-NN: Conv, depthwise Conv, pointwise Conv, pooling, plne prepojená vrstva
→ pravdepodobnosť pískania
→ rozhodovacia logika
→ odpoveď z reproduktora
→ pauza
→ znova počúvať
```

Overenie zlatými vektormi prichádza skôr, než sa budeme spoliehať na živé akustické testy:

```
ten istý referenčný priebeh
→ vstupná časť v Pythone
→ vstavaná vstupná časť
→ porovnanie medzivýsledkov
```

Je to zásadné: správna CNN môže aj tak zlyhať, ak sa škálovanie FFT, Mel filtre alebo normalizácia medzi Pythonom a firmvérom líšia.

## Súčasné súbory projektu

| Účel | Súbory |
|---|---|
| Hlavný kontrolný bod V4 | `models/best_model_v4_microbit.pt` |
| Reprodukovateľné rozdelenie | `data/splits/train.csv`, `validation.csv`, `test.csv`, `split_summary.json` |
| História trénovania a audit | `outputs/logs/training_history.csv`, `outputs/logs/model_audit.json` |
| Referenčná implementácia | `src/audio.py`, `src/features.py`, `src/microbit_channel.py`, `src/dataset.py`, `src/model.py`, `src/model_audit.py`, `src/train.py`, `src/evaluate.py` |

## Súčasný inžiniersky záver

Projekt sa posunul od klasifikátora na overenie konceptu k architektúre navrhnutej okolo skutočného vstavaného cieľa. Kľúčovým výsledkom nie je iba skóre klasifikácie. V4 dosahuje všetko toto naraz:

- ≈ 99 % vyvážený výkon na validácii;
- robustnosť voči menovitému simulovanému kanálu micro:bitu;
- 46,9 k trénovateľných parametrov;
- 2,33 M MAC na inferenciu;
- ≈ 54 KiB odhadovaný INT8 blob modelu;
- ≈ 38 KiB špičková dvojica aktivácií;
- úspešné rozpoznanie pískania zo skutočného mikrofónu.

Predchádzajúca sieť V3 bola štatisticky silná, ale nezmestila sa do pamäte micro:bitu. V4 si zachováva porovnateľnú schopnosť klasifikácie a zároveň zmenšuje model a pamäť na aktivácie natoľko, že skutočné nasadenie na Cortex-M4 je dôveryhodné.

Zostávajúca neistota je teraz tam, kde má byť:

- skutočné hardvérové snímanie;
- numerická zhoda INT8;
- latencia a pamäť za behu;
- falošne pozitívne výsledky z prostredia;
- akustika konečnej krabičky.

Tieto veci sa budú merať priamo na micro:bite namiesto odhadovania v softvéri.

**Navigation:** [⬆️ Implementation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
