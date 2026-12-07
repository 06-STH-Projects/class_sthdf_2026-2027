---
fm_version: "1.0.1"
fm_build: "2026-12-07T13:45:00+00:00"
fm_version_comment: ""
guid: "f06f1300-172a-4591-aecf-32684a9323ed"
dao: "class_sthdf_dashboard"
title: "code structure"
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
sidebar_position: 5
---
<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

# Štruktúra kódu

**Autori:** Ondrej Špánik (ST017), Aymeric Portal (ST042)

> Prevzaté z dokumentácie projektu: [knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/implementacia/struktura-kodu](https://knifes.nightjar.gift/sk/sthdf/ST017-OndrejSpanik/projekty/sdlc/implementacia/struktura-kodu)
> Stránka opisuje návrh s vlastnou doskou (stav október 2026); aktuálny prototyp beží na micro:bite V2 – pozri [06-Implementation](../06-implementation/index.md).

## Štruktúra repozitárov

Dokumentácia a doska sú v dvoch repozitároch:

```
PRJ-042-Documentation/                                     ← documentation (this website)
├── content/docs/{sk,en}/sthdf/ST017-OndrejSpanik/   ← 7Ds, SDLC, Q12, deliverables
├── content/docs/{sk,en}/knifes/knife-0NN/            ← KNIFE blog
└── content/docs/assets/                              ← images, part SVGs, enclosure renders

ST-017-MOTHERBOARD/                               ← boards, firmware, enclosure
├── LELEK_board_v13.fzz, LELEK_board_v13L.fzz     ← Fritzing (schematic, breadboard, PCB)
├── docs/v13_parts.md …                           ← parts and checks of every version
├── firmware/whistle/whistle.ino, whistle_sim.py  ← ESP32-S3 firmware + Python model of the detector
├── enclosure/
│   ├── smvit-cnc-v2-correction.blend             ← Blender model
│   ├── nightjar_v2.py, render_v2.py, make_guide_pdf.py
│   ├── NIGHTJAR_V2_GUIDE.md / .pdf
│   └── stl_v2/                                   ← halves, blanks, button, part blocks, report_v2.json
├── fritzing-sim/                                 ← patched Fritzing simulator (audio)
├── ml/cnn_budget.py                              ← CNN budget (KNIFE-009, backlog)
└── lelek_churr.wav / .mp3                        ← the sound
```

## Firmvér – `firmware/whistle/whistle.ino`

Celý firmvér má ≈ 130 riadkov a beží na ESP32-S3 (v13 / v13L). Kľúčové rozhodnutia:
- **Detektor pískania bez ďalšieho čipu:** vzorkovanie 8 kHz v blokoch po 32 ms (256 vzoriek); Goertzelove filtre v pásme 906–3500 Hz nájdu najsilnejší tón a „tonalita“ je podiel energie bloku v ňom (čistý tón ≈ 1, šum 0,02–0,1, reč a tlieskanie pod 0,45).
- **Pískanie = 8 tonálnych blokov za sebou** (256 ms), výška sa medzi blokmi zmení najviac o ≈ 190 Hz.
- **Mikrofón vypnutý počas hrania:** `micPower(false)` pred zapnutím Q1, po vrčaní `micPower(true)` a 200 ms na ustálenie.
- **Prehrávač bez sériovej linky:** DFPlayer Pro hrá hneď po zapnutí – firmvér len pripojí jeho zem cez Q1 na 7 s (≈ 1 s štart + 6 s vrčanie).
- **Bezpečný štart:** R5 drží Q1 vypnutý, kým `setup()` nenastaví CTRL na LOW.
- Rovnaký detektor v Pythone (`whistle_sim.py`) je otestovaný na pískaní, tichom pískaní, krátkom cvrlikaní, šume, reči, tlieskaní a samotnom vrčaní; **stály tón 2 kHz (rúra, telefón) sa tiež počíta ako pískanie**. Firmvér ešte nebol skompilovaný ani spustený na hardvéri.

### Piny (v13 / v13L)

```cpp
#define LELEK_BOARD 13      // 9 (v9 / v9L, ESP32), 10-12 (ESP32-S3), 13 (v13 / v13L, ESP32-S3)
#if LELEK_BOARD >= 13
const int MIC_PIN     = 4;   // ADC1 channel 3 (ESP32-S3 ADC1 is GPIO1-10); MIC
const int CTRL_PIN    = 5;   // switches Q1; CTRL (S3 strapping pins 0, 3, 45, 46 avoided)
const int MIC_PWR_PIN = 6;   // powers the MAX9814 (about 3 mA); MICPWR. Low while the churr plays
#endif
```

### Konštanty a hlavná slučka

```cpp
const int   FS        = 8000;          // sample rate, Hz
const int   N         = 256;           // samples per block (32 ms)
const int   KMIN      = 29, KMAX = 112;// Goertzel bins 906..3500 Hz
const float TONAL     = 0.45f;         // share of the block's energy in the strongest tone
const float LEVEL     = 20.0f;         // RMS floor in ADC counts (about 15 mV); below it is silence
const int   HOLD      = 8;             // tonal blocks in a row = 256 ms of whistle
const int   DRIFT     = 6;             // allowed pitch change per block, in bins (~190 Hz)
const uint32_t PLAY_MS     = 7000;     // player boot (not yet measured, ~1 s) + the 6.0 s churr
const uint32_t COOLDOWN_MS = 1500;     // v9-v12: ignore the room's echo of the churr afterwards
const uint32_t MIC_SETTLE_MS = 200;    // v13: after the microphone is powered, its bias and AGC
                                       // settle (time not measured); those blocks are thrown away

static float buf[N];
static float coefs[KMAX + 2];
static void micPower(bool on) {
  if (MIC_PWR_PIN < 0) return;
  digitalWrite(MIC_PWR_PIN, on ? HIGH : LOW);
  if (on) delay(MIC_SETTLE_MS);        // nothing is sampled while it settles
}
// ... setup(), sampleBlock() and goertzel() omitted ...
void loop() {
  static int run = 0, last = -100;
  static float p[KMAX + 2];

  const float e = sampleBlock();
  const float rms = sqrtf(e / N);
  float best = 0;
  int kb = -100;
  if (e > 0 && rms > LEVEL) {
    for (int k = KMIN - 1; k <= KMAX + 1; k++) p[k] = goertzel(k);
    for (int k = KMIN; k <= KMAX; k++) {
      const float r = 2.0f * (p[k - 1] + p[k] + p[k + 1]) / (N * e);
      if (r > best) { best = r; kb = k; }
    }
  }
  const bool tonal = best > TONAL;
  if (tonal) run = (abs(kb - last) <= DRIFT) ? run + 1 : 1;
  else run = 0;
  last = tonal ? kb : -100;

  if (run >= HOLD) {
    Serial.printf("whistle at %d Hz\n", kb * FS / N);
    micPower(false);                   // v13: the microphone is fully off before the player starts
    digitalWrite(CTRL_PIN, HIGH);      // the player gets its ground: it boots and churrs
    delay(PLAY_MS);                    // (only heard if the button is held)
    digitalWrite(CTRL_PIN, LOW);       // the player loses its ground: silent at once
    if (MIC_PWR_PIN >= 0) micPower(true);   // v13: listening again right away (after settling)
    else delay(COOLDOWN_MS);
    run = 0; last = -100;
  }
}
```

## Nastavenie Arduino IDE
1. Boards Manager: **esp32** od Espressif Systems.
2. Board: **ESP32S3 Dev Module**; v súbore nastav `#define LELEK_BOARD 13`.
3. Nahrávanie cez USB-C vývojovej dosky. **v13:** polovice musia byť rozobraté a tlačidlo držané (doska má napájanie len cez tlačidlo). **v13L:** drž tlačidlo počas nahrávania (inak je ESP32-S3 v resete) alebo odpoj vodič EN.
4. Sériový monitor 115200 Bd vypíše `whistle at … Hz` pri každom rozpoznaní.
5. Test bez hardvéru: `python3 whistle_sim.py ../../lelek_churr.wav`.

## CAM – Autodesk Fusion

Polovice sa importujú ako mesh (`nightjar_v2_left_half.stl`, `nightjar_v2_right_half.stl`, jednotky mm, dĺžka 313,2 mm); polotovar 333,3 × 120 × 60 mm na X −10, Y −10, Z 0 (alebo `nightjar_v2_stock_*.stl`).

| Upnutie | Operácia | Nástroj | Poznámka |
|---|---|---|---|
| A (deliaca plocha hore) | 2 registračné otvory v 10 mm okraji | Ø 8 | na otočenie polovice |
| A | kapsy (2D adaptive / pocket) | Ø 8 plochá, dosah ≥ 45 mm | najhlbšia: reproduktor 41,4 mm; vnútorné rohy R4 |
| A | otvory pre kolíky 4 × Ø 8,2, hĺbka 15,5 | Ø 8,2 vrták alebo helix Ø 8 | v oboch polovicách |
| A (ľavá polovica) | mriežka 19 × Ø 3,5 z dna kapsy reproduktora | Ø 3,5 vrták | ≈ 10 mm hlboko, otvorí sa zvonku |
| A | drážka mikrofónu pozdĺž švíku (z 72,5) | Ø 3 guľová | 1,5 mm v každej polovici |
| B (deliaca plocha dole) | hrubovanie vonkajšku | Ø 6–8 plochá / bull-nose | nechať 0,5 mm |
| B | dokončenie | Ø 3 guľová (Ø 1,5 voliteľne na hlavu a zobák) | krok 0,2 mm; mostíky alebo tenká vrstva pri deliacej ploche |

Otáčky a posuvy nastaví obsluha CNC podľa stroja a nástrojov; smrek sa trhá – ostré nástroje, jemný krok.

Starší firmvér pre skoršie dosky je v histórii repozitára; vývoj dosiek je v [KNIFE blogu](https://knifes.nightjar.gift/sk/knifes/).

**Navigation:** [⬆️ Implementation](./index.md) · [⬆️ SDLC](../index.md) · [⬅️ Projekt](../../index.md)
