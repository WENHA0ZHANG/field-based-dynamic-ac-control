# Field evaluation of dynamic bedroom air-temperature control for sleep in real homes: implementation fidelity and exploratory sleep outcomes

This repository contains the data and the control prototype code for the paper:

> Wenhao Zhang, Adrian Chong, Hui Zhang, Stefano Schiavon, Clayton Miller.
> *Field evaluation of dynamic bedroom air-temperature control for sleep in real homes: implementation fidelity and exploratory sleep outcomes*.
> Building and Environment 304 (2026) 115100.
> https://doi.org/10.1016/j.buildenv.2026.115100
>
> Preprint (SSRN): https://papers.ssrn.com/sol3/papers.cfm?abstract_id=7729270

```
@article{ZHANG2026115100,
title = {Field evaluation of dynamic bedroom air-temperature control for sleep in real homes: implementation fidelity and exploratory sleep outcomes},
author = {Wenhao Zhang and Adrian Chong and Hui Zhang and Stefano Schiavon and Clayton Miller},
journal = {Building and Environment},
volume = {304},
pages = {115100},
year = {2026},
issn = {0360-1323},
doi = {https://doi.org/10.1016/j.buildenv.2026.115100}
}
```

## Study overview

The data come from Phase 2 of the HEATS (Heat Exposure, AcTivity, and Sleep) field study. The study took place in occupied bedrooms in Singapore and was run as a micro-randomized trial (MRT): each night was assigned with equal probability to **dynamic control** or **baseline control**.

On dynamic nights, a predefined fall–rise air-temperature profile was applied around each participant's habitual AC setpoint (*T*<sub>reference</sub>):

1. **Pre-sleep** (about 1 hour before typical bedtime): *T*<sub>reference</sub> + 1 °C
2. **Bedtime** (evening watch survey submitted): return to *T*<sub>reference</sub>
3. **Early sleep** (after 1/5 of planned time in bed): *T*<sub>reference</sub> − 1 °C
4. **Later sleep** (after 1/2 of planned time in bed): return to *T*<sub>reference</sub>
5. **Wake time**: AC turned off

On baseline nights the same automation window was used, but the setpoint stayed at the habitual temperature.

Participant codes:

| Cohort | Codes | Homes |
| --- | --- | --- |
| `vala` | `vala001`, `vala003` | 2 homes |
| `yanta` | `yanta001`–`yanta007`, `yanta009`–`yanta016` | 15 homes (`yanta008` withdrew and is not included) |

`vala002` (Subject 2 in the paper) is not included in this release, so it contains 17 of the 18 participants analysed in the paper.

## Repository structure

```text
.
├── aws/                                  # AWS Lambda prototype for nightly AC control (MIT licence)
├── data/                                 # de-identified data (CC BY-NC 4.0)
│   ├── vala/
│   │   ├── processed/{id}/               # one folder per participant
│   │   └── vala_watch_survey.json        # Cozie watch-survey schema (evening/morning EMA)
│   └── yanta/
│       ├── processed/{id}/
│       ├── yanta_watch_survey.json
│       └── yanta_outdoor_pm25_data.parquet.gzip
├── docs/
│   ├── PROCESSING.md                     # processing, calibration and de-identification
│   ├── atmocube_calibration_offsets.csv  # per-device calibration offsets and usage
│   └── participant_windows.csv           # time window released for each participant
├── LICENSE                               # MIT (code)
├── LICENSE-DATA                          # CC BY-NC 4.0 (data) + conditions of use
└── README.md
```

Each participant folder contains the same family of Parquet files (`*.parquet.gzip`):

| File | Source | Contents |
| --- | --- | --- |
| `{id}_cozie_data.parquet.gzip` | [Cozie Apple](https://cozie.app/) + Apple Watch / HealthKit | Evening and morning EMA surveys, sleep stages, heart rate, HRV, wrist temperature, activity |
| `{id}_atmocube_data.parquet.gzip` | Atmocube bedroom monitor (1-min) | Air temperature, relative humidity, CO₂, PM, noise, light, VOC and related indoor-environment variables |
| `{id}_qualtrics_data.parquet.gzip` | Qualtrics | Onboarding, optional bi-weekly and exit questionnaires (sleep-health scales, housing, basic demographics) |
| `{id}_jitai_data.parquet.gzip` | HEATS notification system | Notifications sent to the participant and the nightly randomised assignment (`MRT_probability`) |
| `{id}_all_data.parquet.gzip` | All of the above | The four tables stacked and sorted by time, with a `source` column (not resampled to a common grid) |

`yanta_outdoor_pm25_data.parquet.gzip` contains hourly outdoor PM2.5 for the five Singapore regions (north, east, south, west, central).

## Data notes

- **Processed data only.** The original database exports are not distributed. All files are indexed by a timezone-aware `timestamp` (`Asia/Singapore`).
- **De-identification.**
  - Removed:
    - all location data (GPS, altitude, location metadata);
    - IP addresses;
    - device, push-notification and server identifiers;
    - date of birth;
    - nationality, race/ethnicity and marital status;
    - years in Singapore;
    - employment and industry;
    - household income;
    - all free-text answers.
  - Coarsened:
    - date of birth is replaced by age at onboarding;
    - bedroom floor is replaced by a band.

  Details are in [`docs/PROCESSING.md`](docs/PROCESSING.md).
- **Processing.** No stream was resampled, interpolated, filtered or gap-filled. Atmocube temperature and humidity also come with calibrated columns, which apply a constant per-device offset (see `docs/atmocube_calibration_offsets.csv`). The full description is in [`docs/PROCESSING.md`](docs/PROCESSING.md).

## Key variables

### Bedroom environment (`*_atmocube_data`)

| Column | Description |
| --- | --- |
| `temperature`, `humidity` | Atmocube air temperature (°C) and relative humidity (%) as measured |
| `temperature_calibrated`, `humidity_calibrated` | Calibrated values: measured value + constant per-device offset |
| `device_id` | Sensor unit; links to `docs/atmocube_calibration_offsets.csv` |
| `co2`, `pm1.0`, `pm2.5`, `pm4.0`, `pm10`, `voc`, `ch2o` | Indoor air quality |
| `noise`, `light`, `pressure` | Bedroom noise, light and pressure |

### Watch surveys and sleep (`*_cozie_data`)

The evening survey submission (`q_activity == "Going to sleep in my bedroom"`) was the bedtime marker. It triggered nightly control and was used for sleep-onset calculations. The planned wake time (`q_wake_hour`, `q_wake_minute`) set the end of the control schedule.

| Column | Description |
| --- | --- |
| `q_activity` | Survey branch: going to sleep vs. awake in the morning |
| `q_thermal_sensation_evening`, `q_thermal_preference_evening` | Pre-sleep thermal sensation and preference |
| `q_thermal_sensation_last_night`, `q_thermal_preference_last_night` | Overnight thermal sensation and preference |
| `q_sleep_quality`, `q_sleep_disturbance`, `q_sleepiness_evening`, `q_sleepiness_morning` | Subjective sleep outcomes |
| `q_wake_hour`, `q_wake_minute` | Planned next-morning wake time |
| `ts_sleep_awake`, `ts_sleep_core`, `ts_sleep_deep`, `ts_sleep_REM` | Apple Watch sleep-stage segments |
| `ts_heart_rate`, `ts_HRV`, `ts_wrist_temperature` | Overnight physiology |
| `x_*` | Combined `ws_`/`ts_` signals (rules in `docs/PROCESSING.md`) |

The full question wording and response options are in the watch-survey JSON files.

### Questionnaires (`*_qualtrics_data`)

`qualtrics_survey` labels each row as `onboarding`, `bi-weekly` or `exit`. The questionnaires cover:

- sleep-health scales: PSQI, ISI, ESS, STOP-BANG items, DASS-21, HSP items and life satisfaction;
- sleep habits;
- the bedroom and housing;
- the habitual AC setpoint;
- basic demographics: gender, `age_at_onboarding_years`, height, weight and housing type.

### Notifications and randomisation (`*_jitai_data`)

- Survey reminders and behaviour-change prompts that were sent to the participant.
- The nightly randomised assignment (`MRT_probability`: 1 = dynamic, 0 = baseline).

## Control prototype (`aws/`)

The IoT prototype ran on AWS Lambda. It polled Cozie survey data and Sensibo Sky status, then sent infrared AC commands according to that night's MRT assignment.

| File | Role |
| --- | --- |
| `lambda_function.py` | Lambda entry point: nightly loop, override detection, dispatch to dynamic or baseline control |
| `dynamic_control.py` | Fall–rise setpoint schedule on intervention nights |
| `baseline_control.py` | Constant habitual-setpoint control on baseline nights |
| `get_sleep_schecule.py` | Maps current time onto pre-sleep / early-sleep / later-sleep phases |
| `sleep_flag.py` | Detects the evening "going to sleep" survey |
| `mrt_probability.py` | Fixed 0/1 nightly randomisation table (0 = baseline, 1 = dynamic) for the period covered by the data |
| `sensibo_api.py` | Sensibo API helpers for reading AC state and sending setpoints |
| `db_functions.py` | InfluxDB read/write helpers |
| `config.py` | Deployment settings with placeholder credentials |

To test the code locally, fill in the placeholders outside version control, for example in `aws/config_local.py` or through environment variables. Never commit device IDs, API keys or database passwords.

## Loading the data

```python
import pandas as pd

atmo = pd.read_parquet("data/yanta/processed/yanta001/yanta001_atmocube_data.parquet.gzip")
cozie = pd.read_parquet("data/yanta/processed/yanta001/yanta001_cozie_data.parquet.gzip")
print(atmo.index.tz)                       # Asia/Singapore
print(atmo[["temperature_calibrated", "humidity_calibrated"]].describe())
```

## Licence and conditions of use

- **Data** (`data/` and the CSV files in `docs/`): [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/). You may use the data for research and other non-commercial purposes if you cite the paper above. Commercial use requires prior written permission from the authors. See [`LICENSE-DATA`](LICENSE-DATA).
- **Code** (`aws/`): MIT, see [`LICENSE`](LICENSE).
- **Text and figures** in this README and in `docs/`: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).

The study protocol was approved by the National University of Singapore Institutional Review Board (NUS-IRB-2023-1031). Participants were informed that research data without personally identifiable information may be published.

By using the data you agree:

- not to attempt to identify any participant, household or dwelling, alone or by linking with other data;
- to inform the authors if you find information that could identify a participant.

Questions about the data can be raised as a GitHub issue or sent to the corresponding author of the paper.
