# 📊 Final Project Part I: Simulating Electricity Consumption for 2024

This notebook generates a realistic, hourly electricity consumption dataset for Albstadt-Sigmaringen University for the entire year 2024. The goal is to simulate Scope 2 emissions from purchased electricity, using believable patterns and assumptions.

---

## 🧠 Project Overview

- **Goal:** Create a synthetic dataset of hourly electricity usage (in kWh) for every hour of 2024.
- **Why:** The university has no existing data, so we simulate it using known patterns.
- **Output:** A CSV file with 8,784 rows (366 days × 24 hours) showing hourly consumption.

---

## ⚙️ Step-by-Step Approach

### 1. Configuration

We define key parameters:
- `ANNUAL_TOTAL_KWH`: Total electricity used in the year (e.g., 3.5 million kWh).
- `TIMEZONE`: Local time zone (Europe/Berlin).
- `NOISE_SIGMA`: Random variation to make data realistic.
- `SEASON_AMPLITUDE`: How much consumption varies by season.
- `HOLIDAYS_2024`: List of public holidays in Baden-Württemberg.

### 2. Daily Pattern (Hour Multiplier)

Electricity usage changes throughout the day:
- Low at night (00:00–06:00).
- Ramps up in the morning (06:00–09:00).
- Peaks during working hours (09:00–12:00 and 13:00–16:00).
- Drops in the evening and night.

### 3. Weekly Pattern (Weekday Multiplier)

Campus activity varies by day:
- Weekdays (Mon–Thu): Full load.
- Friday: Slightly reduced.
- Weekends: Much lower.
- Holidays: Very low (50% of normal weekday).

### 4. Seasonal Pattern (Season Multiplier)

Consumption changes with the seasons:
- Higher in winter (heating, lighting).
- Lower in summer.
- Modeled using a sine wave across the year.

### 5. Special Events (Event Multiplier)

During exam weeks (February and July), daytime usage increases slightly:
- +8% boost during weekdays from 09:00–16:00.

### 6. Random Noise

We add small random variation to each hour:
- Simulates unpredictable fluctuations.
- Keeps data from looking too perfect.

---

## 🧮 Final Calculation

We multiply all the factors:
```text
kWh = season × weekday × hour × event × noise