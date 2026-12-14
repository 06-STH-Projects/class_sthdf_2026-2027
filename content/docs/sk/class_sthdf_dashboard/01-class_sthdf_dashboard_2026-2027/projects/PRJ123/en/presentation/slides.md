---
# 🧩 Versioning – systém dopĺňa automaticky
fm_version: "1.0.1"

# Dátum buildu – generuje skript
fm_build: "2026-09-17T09:24:30.610935+00:00"

# Poznámka k verzii – voliteľné
fm_version_comment: ""


# 🆔 IDENTITY --------------------------------------------------------

# ID generuje CLI / skript

# Unikátne UUID – generuje skript
guid: "b190b1c5-da32-50ce-9b2b-33259f76d208"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Presentation"
sidebar_position: 2

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Blotly — Presentation"


# 👥 AUTHORSHIP ------------------------------------------------------

# Hlavný autor – z globálneho configu
author: "Viliam Vachan"

# Zoznam autorov – generuje skript
authors:
  - "Viliam Vachan"
  - "Tomáš Majerník"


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
locale: "en"


# 🕒 LIFECYCLE --------------------------------------------------------

# Dátum vytvorenia – generuje skript
created: "2026-09-17 11:24"

# Dátum poslednej úpravy – dopĺňa človek
modified: "2026-09-17 11:24"

# Stav dokumentu – default "backlog"
status: "done"

# Viditeľnosť – default "public"
privacy: "public"


# ⚖ INTELLECTUAL PROPERTY -------------------------------------------

# Držiteľ práv k obsahu – dopĺňa skript
rights_holder_content: "Viliam Vachan, Tomáš Majerník"

# Systémový vlastník práv
rights_holder_system: "CAA / KNIFE / LetItGrow"

# Licencia
license: "CC-BY-NC-SA-4.0"

# Disclaimer
disclaimer: "Use at your own risk. Methods provided as-is; participation is voluntary and context-aware."

# Copyright
copyright: "© 2026 Viliam Vachan, Tomáš Majerník"


# 🔗 ORIGIN / PROVENANCE ---------------------------------------------

# Repozitár pôvodu
origin_repo: ""

# URL pôvodného repozitára
origin_repo_url: "https://github.com/Vilvac003/PRJ-123-Blotly"

# Commit pôvodu
origin_commit: ""

# Branch pôvodu
origin_branch: ""

# Systém pôvodu (CAA/KNIFE/STHDF…)
origin_system: "CAA"

# Pôvodný autor
origin_author: "Viliam Vachan"

# Importovaný zdroj
origin_imported_from: ""

# Dátum importu
origin_import_date: ""


# 🧱 RESERVED ---------------------------------------------------------

fm_reserved1: ""
fm_reserved2: ""
---

<!-- class_sthdf_dashboard_INSTANCE_ID: 01-class_sthdf_dashboard_2026-2027 -->

[🏠 Home](../../../../index.md) · [⬅️ Up](../index.md) · [🌐 Slovensky](../../presentation/slides.md)

# PRJ123 — Presentation

## Blotly — a home meter of hair oiliness

![Taking a sample with blotting paper at the hair roots](../img/titulka.jpg)

## Healthy hair starts at the scalp

All hair is different. Some gets greasy by the second day, some lasts a whole week. So many of us wash it every day "just in case", while others wait too long. Your scalp knows best what it needs – we just have no way of finding out.

**Blotly** is a small helper for hair care. With a simple measurement it shows how much sebum ends up on a paper strip from your hair and scalp. The number helps you set your routine: when to wash, which shampoo to try and how changes affect your hair.

- **Know your hair.** A number instead of a guess.
- **Set your routine.** Watch how your hair reacts to a shampoo and to changes in care.
- **Give it exactly what it needs.** No unnecessary washing and no unnecessary waiting.

**Blotly — Wash today? Measure, don't guess.**

| | |
|---|---|
| ![Blotly assembly](../../img/blotly-assembled.png) | ![Prototype](../../img/real-breadboard-overview.jpg) |

*Viliam Vachan (ST048), Tomáš Majerník (ST039)*

**In short:** Blotly is a low-cost meter of hair oiliness. A blotting paper soaks up sebum from the hair, an LED shines through it and a light sensor measures how much light got through. More sebum means more light. The display shows the number. **The prototype works** – you can watch it in the video.

We set out to find out whether hair oiliness can be measured cheaply at home. The result is a small device that shows a number instead of a guess.

▶ [Measurement video (22 s)](../../video/blotly-demo.mp4)

## The problem: we wash out of habit

![Washing hair too often or too rarely](../img/dve-krajnosti.jpg)

There is no single correct number of washes – all hair needs something different. When you wash rarely, sebum stays on the scalp longer and can irritate it. When you wash more often than needed, it costs time and money, and a harsh shampoo can dry your skin. Blotly gives you a number instead of a guess.

## What surveys and studies say

| Finding | Source |
|----------|-------|
| Washing habits differ a lot: of more than 2,000 women asked, 45% washed 2–3 times a week, 21% every other day and only about 1 in 10 daily. | [Philip Kingsley survey, 2025](https://www.saloninternational.co.za/post/how-often-do-women-wash-their-hair-every-week) |
| Dandruff affects roughly half of adults. | [Borda and Wikramanayake, 2015](https://pmc.ncbi.nlm.nih.gov/articles/PMC4852869/) |
| Wash frequency is linked to scalp condition and satisfaction with hair. In the Asian population studied, washing more often did better than once a week. | [Punyani et al., 2021](https://karger.com/sad/article/7/3/183/295193/) |
| The hair and scalp care market is estimated to reach about USD 150 billion by 2033. | [Grand View Research](https://www.grandviewresearch.com/press-release/global-hair-care-market) |

Our conclusion: people care for their hair in very different ways, spend a lot of money on it and mostly decide by feel.

## What Blotly is used for

- **Deciding whether to wash.** Measure in the morning and see from the number whether washing can wait.
- **Finding your routine.** Measure on regular days and see how fast your hair gets oily.
- **Comparing shampoos and care.** After changing shampoo or washing habits, watch whether your hair gets oily more slowly or faster.
- **Noticing scalp changes.** If the numbers change a lot over a longer time, it may be a reason to talk to a specialist.
- **Showing a client the state of their hair.** Hairdressers and salons get an inexpensive aid for consultations.
- **Learning and building.** Makers and students learn how a sensor, a microcontroller and 3D printing work together.

The value on the display is **relative**: it compares the sample strip with a clean strip you measured before. It is not yet calibrated against a professional instrument, so only compare your own measurements with each other.

*Blotly is an educational prototype and does not replace a doctor or a medical device.*

## Who it is for

- **Everyday people** who want to know when their hair really needs washing.
- **People with a sensitive or quickly oiling scalp** who try shampoos and want to see the difference.
- **Hairdressers and hair studios** as an aid for consultations.
- **Makers, students and schools** as a learning kit.

## How it works in short

Blotly measures how much light passes through a blotting paper. A clean paper is almost opaque, but once it soaks up sebum it becomes translucent. Using it is simple:

- Put a **clean paper** into the device and press the button. The device remembers the baseline value (the reference).
- Take a **sample from your hair** or scalp with a paper, insert it and press the button again.
- The display shows how much light passed compared with the clean paper, in **percent**. A higher number means more sebum.
- Hold the button to delete the reference and start over.

![Measurement principle](../img/principle.svg)

## The mobile app

The device comes with a **finished web app**. It connects to the meter over **Bluetooth** and nothing needs to be installed.

![Sebum Meter app: measurement result and chart by days since washing](../../img/app.jpg)

*Shown in demo mode; the data is simulated.*

- **Guides the measurement in three steps:** press the paper on the scalp, wait for sweat to evaporate, then measure.
- **Puts the result into words:** dry, normal or oily.
- **Keeps a history:** who measured, how many days after washing and which spot on the head.
- **Draws a chart** of how oiliness grows with days since washing, and the data can be downloaded as a table (CSV).

Values in micrograms (µg) and the limits between dry, normal and oily hair are still an **estimate**: the calibration is simulated from a single measured point.

## Who would buy it and for how much

| Solution | Approximate price | Note |
|----------|-----------------|----------|
| [Professional Sebumeter SM 815](https://www.courage-khazaka.com/en/scientific-products/occupational-health/occupational-health/151-sebumeter-e) | on request from the vendor | laboratory instrument |
| Camera scalp analyser | around €160 | shows an image of the skin |
| Cheap testers from online marketplaces | about €15 to €50 | mostly for facial skin, accuracy not stated |
| **Blotly, parts** | **about €30** | our prototype |

Our proposal for selling Blotly (not verified by market research):

- A **kit** for €39 for makers and schools.
- An **assembled device** for €59 for households.
- A **salon pack** for €89 with a supply of papers.
- Repeat sales of **refill papers**.

## Parts

| | | |
|---|---|---|
| ![ESP32-C3](../../img/real-esp32-soldered.jpg) | ![All parts](../../img/real-components.jpg) | ![3D parts](../../img/blotly-exploded.png) |
| ESP32-C3 SuperMini with soldered pins | The parts we ordered | 3D parts of the case |

- ESP32-C3 SuperMini: the "brain" of the device
- BH1750 sensor: measures how much light passed through the paper
- White LED and 2N2222 transistor: shine through the paper
- 0.96″ OLED display (LaskaKit): €5.25
- Button (€0.08) and a two-colour status LED: control and status
- Resistor set €2.90, breadboard €1.60, jumper wires €2.20, 2N2222 transistors €0.05 each
- Compression spring for the sampler €1.08 and blotting papers €2.40
- Black filament for 3D printing the case

The device comes to roughly **€30**. No computer is needed to measure; the display shows the result.

## Technologies in short

- **ESP32-C3:** a small microcontroller (a computer on a chip) that runs our program, reads the button and controls the LEDs and display.
- **BH1750 sensor:** measures illuminance in lux (lx). We use it to measure how much light passed through the paper.
- **I²C:** communication over two wires (SDA and SCL) that several devices can share. Both the sensor and the display use it.
- **2N2222 transistor:** an electronic switch. Through it the ESP32 turns the white LED on and off, so the LED shines steadily and brightly enough from 5 V.
- **OLED display:** a small display showing messages and the result.
- **3D printing (PLA or PETG):** we print the case, the cassette and the sampler from plastic.

## Analysis and initial design

At the start we compared three ways of measuring oiliness:

| Principle | Difficulty | Accuracy | Consumables |
|---------|-----------|----------|--------------------|
| **Optical** (paper + LED + sensor) | medium | high, the most reliable for fat | yes (papers) |
| Capacitive (electrodes on the skin) | low | low to medium, disturbed by sweat | no |
| Camera (microscope and software) | high | medium | no |

We chose the **optical principle** because it uses the same idea as professional instruments and we can build it cheaply.

We wired it step by step so that we knew where a fault was. First we got only the ESP32 and the display running, then we added the sensor:

| | |
|---|---|
| ![First test](../../img/wiring-first-test.jpg) | ![Second test](../../img/wiring-second-test.jpg) |
| First test: ESP32 and display | Second test: the BH1750 sensor added |

In one of the tests the firmware reported that it could not find the sensor ("BH1750 not found") and listed what to check. This is what the error looks like on the display:

![Sensor error](../../img/real-bh1750-not-found.jpg)

## Design

Several diagrams show how we designed the device. The more complex ones (sequence, state and use case) are in the [SDLC](../sdlc/03-solution-architecture/design.md) section.

### Motivation and business diagram

The idea started with a simple question: why are oiliness meters so expensive and why can't we build one ourselves? We found that the principle is simple and the parts are cheap.

![Business diagram](../img/ea-business.png)

![Business class diagram](../img/ea-business-class.png)

Target group: everyday people who want to know when to wash their hair, people with a sensitive scalp, hairdressers and makers.

### Digital twin

A digital twin is a virtual copy of the device. It consists of the 3D model, its dimensions and the measured data. The real case is manufactured from the 3D model.

![Digital twin](../img/ea-digital-twin.png)

### Technology diagram

The diagram shows how the parts relate. The ESP32-C3 talks to the sensor and the display over the I²C bus, controls the white LED and the button through its pins (GPIO) and is powered over USB-C.

![Technology diagram](../img/ea-technology.png)

### Architecture

The electronics are wired on a breadboard. The sensor and the display share two wires (SDA and SCL); a transistor switches the white LED so that it shines steadily.

![Simplified architecture](../img/architecture.svg)

![Breadboard wiring](../../img/wiring-breadboard-layout.jpg)

| Function | ESP32-C3 pin |
|---------|--------------|
| I²C SDA (BH1750, OLED) | GPIO6 |
| I²C SCL (BH1750, OLED) | GPIO7 |
| White LED (via 2N2222) | GPIO4 |
| Status LED – red | GPIO3 |
| Status LED – green | GPIO0 |
| Button | GPIO1 |

The OLED and the BH1750 are powered from 3.3 V. The 5 V pin goes only through a 100 Ω resistor to the white LED (switched by the 2N2222 transistor). The two-colour status LED has a 330 Ω resistor for each colour.

We wrote the ESP32-C3 program in the Arduino environment. It uses two ready-made libraries: one for reading the BH1750 sensor and one for drawing on the display (U8g2). It guides the user with the display and a single button:

- **The first press** measures the clean paper (the reference).
- **Every further press** measures a sample and shows the result in % of the clean paper.
- **A long press** deletes the reference.
- In each measurement the program reads the light five times with the LED off and five times with it on and uses the difference. The reading is steadier and ambient light affects it less.
- The program warns when something is wrong:

| Message on the display | Meaning |
|----------------------|--------|
| `BH1750 not found – Check SDA=6 SCL=7 – VCC=3V3, GND` | the sensor was not found at start-up, the firmware stops |
| `Sensor error` | the sensor could not be read |
| `Too dark – Is the white LED on?` | the reference is too dark (difference under 20 lx), check the white LED and the transistor |
| `SATURATED – Too much light` | the sensor is overexposed, use a larger resistor (220 to 470 Ω) for the LED |

This diagram shows the firmware and hardware components:

![Architecture – components](../img/ea-architecture.png)

### Construction

We designed the case, the cassette and the sampler for 3D printing. They are printed in black PLA or PETG so that no stray light reaches the sensor.

| | |
|---|---|
| ![Assembled model](../../img/blotly-assembled.png) | ![Exploded model](../../img/blotly-exploded.png) |
| Assembled model | Exploded parts |

| Part | Purpose |
|------|------|
| Case (95×60×34 mm) | optical tunnel, openings for the display, button and USB-C |
| Bottom lid | closes the case with four screws |
| Cassette | paper carrier with a 12×12 mm window |
| Sampler with spring | presses the cassette with the same force every time |

![Parts](../../img/explode-annotated.png)

## Versioning and workflow

We used the Git version control system. We wrote the documentation in Markdown and display it with Docusaurus. We drew the diagrams in Enterprise Architect.

### LemonTree

The diagram model is a single Enterprise Architect file (`.qea`). Git cannot merge two people's changes to such a file on its own, so parallel edits would overwrite one version with the other. That is why we tried **LemonTree** by LieberLieber, which compares and merges Enterprise Architect models.

**How we tested it:** we made three copies of our model: a base and two edited versions. In the first we renamed the class "Blotly device" and added an attribute, in the second we renamed "User" and added a new class "BH1750 sensor". In *3-way merge* mode LemonTree found all four changes without a conflict and merged them into a new model.

![Merging the model in LemonTree](../img/lemontree-merge.png)

**What it means for us:** we can both edit the diagrams and merge the changes afterwards. We tested on copies and have not used it in real work yet. We use a 30-day trial licence. After it ends the model stays an ordinary `.qea` file that opens in Enterprise Architect, and we also keep the diagrams as images.

## User manual

![How to use it](../img/workflow.svg)

1. Switch the device on. The display shows "Insert CLEAN strip and press button" and the status LED is red.
2. Insert a clean paper and press the button. The device measures the reference and shows it on the display (841 lx in our case). The LED turns green.
3. Take a sample: press the paper onto your hair or scalp with the sampler.
4. Insert the sample paper and press the button. The display shows the result in %.
   - Every further press is another sample.
   - Holding the button (about 1.5 s) deletes the reference.
   - If the LED is orange and the display says "SATURATED", the sensor is overexposed.

The measurement procedure as an activity diagram:

![Activity diagram](../img/ea-activity.png)

What a real measurement looks like:

[![Measurement demo](../img/demo-strip.jpg)](../../video/blotly-demo.mp4)

▶ [Video: the whole measurement (22 s)](../../video/blotly-demo.mp4) · [Video: start screen (3 s)](../../video/blotly-start.mp4)

| Quantity | Value in the demo |
|----------|------------------|
| Reference of the clean paper | 841 lx |
| Sample – dark (LED off) | 78 |
| Sample – lit (LED on) | 1278 |
| Result (transmittance) | **142.7%** (= 100 × (1278 − 78) / 841) |

The clean paper is the reference (100%). A higher result means the paper lets more light through, so it soaked up more sebum.

## Final prototype

| | |
|---|---|
| ![Prototype](../../img/real-breadboard-overview.jpg) | ![Wiring detail](../../img/real-breadboard-detail.jpg) |

The prototype still runs on a breadboard, without the 3D case.

## Testing with samples

| | | |
|---|---|---|
| ![Argan oil and technical acetone](../../img/test-pomocky.jpg) | ![Storing the reference in the dark](../../img/test-referencia.jpg) | ![Blotting paper and result on the display](../../img/test-papierik.jpg) |
| Supplies for test samples: argan oil and technical acetone | Stored reference of a clean paper (26,115 lx) | Blotting paper and the sample result on the display |

## How Blotly differs

| | Professional instrument | Cheap tester | Blotly |
|---|---|---|---|
| Price | high | low | low (parts about €30) |
| Sample from scalp and hair | yes | mostly made for the face | yes, with a paper |
| Measurement principle described | yes | mostly not | yes, completely |
| Can be repaired and modified | to a limited extent | no | yes |
| Calibrated values | yes | unknown | not yet |

## Conclusions and future work

Blotly is still a prototype, but it works. What we would like to do next:

- **Case:** print it and fit the device into it so that it is light-tight and portable.
- **Repeatability:** take more measurements and check that the device gives the same values.
- **Comparison with a reference instrument:** find out how well our percentages match a professional sebumeter.
- **Oiliness levels:** verify the preliminary limits for dry, normal and oily hair on more people.
- **App:** it is finished; next we want to add a more accurate calibration.
- **Different hair and papers:** test more hair types and papers.

![Blotly poster](../img/poster-preview.png)

[Download the poster (PDF)](../files/blotly-poster.pdf)
