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
guid: "5b105ab9-0343-55af-83c8-d2d83ca8ce98"


# 🧭 CONTEXT ---------------------------------------------------------

# DAO / doména (knife, sdlc, q12, 7ds...) dopĺňa skript
dao: "class_sthdf_dashboard"

# Názov zápisu – dopĺňa používateľ
title: "Build instructions"
sidebar_position: 17

# Krátky popis – dopĺňa používateľ (voliteľné)
description: "Blotly — Build instructions"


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

[🏠 Home](../../../../../index.md) · [⬅️ Up](index.md) · [🌐 Slovensky](../../../sdlc/06-implementation/setup-instructions.md)

# ⚙️ Setup Instructions

## 1. 3D printing
- PLA or PETG, 0.2 mm layers.
- Print the case and the cassette in **black** filament so that the optics stay light-tight.
- Print the case upside down, the sampler housing cap down and the piston foot down.

## 2. Breadboard wiring
Wire in steps and after each step check that the display works.

**Step 1 – ESP32-C3 and OLED (steps 1 to 16):**

![First test](../../../img/wiring-first-test.jpg)

**Step 2 – add the BH1750 sensor (steps 17 and 18):**

![Second test](../../../img/wiring-second-test.jpg)

**Step 3 – complete wiring** (transistor with the white LED, status LED, button):

![Complete wiring](../../../img/wiring-breadboard-layout.jpg)

Pin numbers:

| Function | ESP32-C3 pin |
|---------|--------------|
| I²C SDA (BH1750, OLED) | GPIO6 |
| I²C SCL (BH1750, OLED) | GPIO7 |
| White LED (via 2N2222) | GPIO4 |
| Status LED – red | GPIO3 |
| Status LED – green | GPIO0 |
| Button | GPIO1 |

The OLED and the BH1750 are powered from 3.3 V. The 5 V pin goes only through a 100 Ω resistor to the white LED (switched by the 2N2222 transistor). The two-colour status LED has a 330 Ω resistor for each colour.

## 3. Firmware
The firmware written in Arduino is uploaded to the ESP32-C3. It uses the BH1750 and U8g2 libraries. If the sensor is wired incorrectly, the firmware prints "BH1750 not found – Check SDA=6 SCL=7 – VCC=3V3, GND". After a correct start the display shows "Sebum meter test – Insert CLEAN strip and press button". What the firmware does is described in the [presentation](../../presentation/slides.md).

## 4. First measurement
1. After switching on, the firmware tests the LEDs (red, green, white) and reads the I²C bus. The display shows **"Sebum meter test – Insert CLEAN strip and press button"** and the status LED is red (no reference yet).
2. **First button press = reference.** With the white LED off and on, the BH1750 sensor measures "dark" and "lit" (each as the average of 5 readings); the reference is `lit − dark`. Display: **"Reference saved 841 lx – Now insert a sample"**, the status LED turns green.
3. **Every further press = a sample.** Insert the sample paper and press the button. The display shows "Sample 1 (vs clean)" and the transmittance of the paper in % of the reference, in the demo **142.7 %** (dark 78, lit 1278).
4. **A long press (1.5 s)** deletes the reference and the procedure starts over.

Status LED: red = no reference or an error, green = ready, orange (both colours) = the sensor is overexposed ("SATURATED"). The results are also sent to the serial monitor (115200) as CSV.

## 5. Fitting into the case
After printing, put the sensor into the pocket under the optical tunnel and the LED into the bore above the tunnel, then close the lid with four M3×8 screws. Put the spring into the sampler and secure the piston with a pin (M3 screw).
