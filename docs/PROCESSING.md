# Data processing and provenance

This document describes how the files in `data/*/processed/` were produced. There are two steps:

1. **Database export to processed tables.** This is the HEATS study pipeline, applied to every participant.
2. **Preparation of the public release.** This step (release of 2026-12-15) applies a time window and de-identification.

The original database exports (`raw/`) are not distributed.

## 1. Database export to processed tables

No stream was resampled, interpolated, smoothed, filtered for outliers or gap-filled. Gaps in the original records remain gaps. Each file keeps its native time stamps.

### Common to all streams

- The time stamp index was converted from UTC to `Asia/Singapore` (UTC+8). Only the time zone changed; each record still marks the same instant.
- Columns that were empty for a participant were dropped.

### Atmocube (`*_atmocube_data`)

- Native resolution is 1 minute. Rows and values are identical to the export.
- Columns renamed: `pm1` to `pm1.0`, `pm25` to `pm2.5`, `pm4` to `pm4.0`.
- Columns removed:
  - Device and network metadata (device name, serial number, IP address, internal record IDs).
  - Several vendor-derived indices (`abs_humidity`, `iaqi`, `eiaqi`, `tci`, `avti`, `vocindex`, `noxindex`).
- Columns added: `temperature_calibrated` and `humidity_calibrated`.

### Atmocube calibration

Each Atmocube was calibrated in the laboratory against a co-located reference temperature/humidity logger before its first deployment. Calibration used one constant offset per device; the slope was fixed at 1:

```
temperature_calibrated = temperature + b_T
humidity_calibrated    = humidity    + b_RH
b = mean(reference − Atmocube) over the calibration period, then checked on a separate validation period
```

- Offsets were not changed between deployments.
- There is no drift correction.
- Device IDs, calibration and validation periods, offsets, and the participants who used each device are listed in [`atmocube_calibration_offsets.csv`](atmocube_calibration_offsets.csv).
- The `device_id` column in each Atmocube file links every record to its device.

### Cozie / Apple Watch (`*_cozie_data`)

- Rows and values are identical to the export. Only the order of rows with identical time stamps may differ.
- Columns removed: app configuration fields, server and API fields, and push-notification and device identifiers.
- The `ws_*` (watch survey upload) and `ts_*` (time-series upload) versions of the same HealthKit signal were combined into `x_*` columns:
  - Sleep stages (`x_sleep_REM`, `x_sleep_core`, `x_sleep_deep`, `x_sleep_awake`, `x_sleep_in_bed`, `x_sleep_unspecified`): `x = ts`, filled with `ws` where `ts` is missing.
  - `x_heart_rate`, `x_HRV`, `x_noise` (environmental audio exposure), `x_stand_time`, `x_step_count_watch`: `x = ws`, filled with `ts` where `ws` is missing.
  - `x_sleep` is the sum of the REM, core, deep, unspecified and awake segments. `in_bed` is not included.
- `dT` is the time in minutes since the participant's previous watch-survey response.

### Qualtrics (`*_qualtrics_data`)

- Questionnaire exports were deduplicated by `Response ID`.
- Answers are unchanged, except that literal `"nan"` strings were set to missing.
- `qualtrics_survey` labels each response as `onboarding`, `bi-weekly` or `exit`.

### Notifications and randomisation (`*_jitai_data`)

- Kept rows:
  - notifications that were actually sent (`action == "send notification"`);
  - the nightly micro-randomised assignment records (`MRT_probability`: 1 = dynamic, 0 = baseline).
- Removed rows: internal "no notification" decision-log rows.

### Merged file (`*_all_data`)

`{id}_all_data` stacks the four tables above vertically and sorts them by time. The `source` column says which table each row came from.

The streams are **not** resampled to a common time grid and are **not** merged row-wise. Align them yourself when your analysis needs it, for example by nearest time stamp or by nightly windows.

## 2. Preparation of the public release (2026-12-15)

### Time window

Each participant's files cover only their Phase 2 stage-1 deployment. The windows are listed in [`participant_windows.csv`](participant_windows.csv).

- **Start:** 00:00 on the day the bedroom sensor was installed, which is the first Atmocube record.
- **End:** 24:00 on the later of two dates:
  - the stage-1 exit questionnaire;
  - the morning after the participant's last study night.

The cut was applied to every stream. Columns that are empty within the window, and category levels that occur only outside it, were then removed. Records outside the window are not part of this release. They include:

- follow-up deployments in 2026;
- smartwatch data that kept syncing after a participant finished the study;
- test records made before installation.

For the 17 participants in this release, the window keeps all 530 of their study nights analysed in the paper. `vala002` (Subject 2 in the paper) is not included. The randomisation table in `aws/mrt_probability.py` was shortened to the same period.

### De-identification

- **Cozie:** removed all location data:
  - GPS latitude, longitude and altitude;
  - location accuracy, floor, acquisition method and source device;
  - location time stamps;
  - the `q_location*` answers.

  Also removed push-notification IDs and survey-configuration URLs.
- **Qualtrics:**
  - Removed:
    - IP address and GPS location;
    - recipient name and e-mail fields;
    - external reference;
    - date of birth;
    - nationality, race/ethnicity and marital status;
    - years in Singapore;
    - employment status and industry;
    - household income;
    - all free-text answers;
    - participant-typed ID fields;
    - follow-up (phase 2) responses.
  - Added:
    - `age_at_onboarding_years` (whole years at the onboarding questionnaire), which replaces the date of birth;
    - `bedroom_floor_band` (`1-5`, `6-10`, `11-20`, `21+`), which replaces the exact floor.
- **Atmocube:** removed two rows that held a vendor API error page instead of sensor data.
- **All files:** participants are identified only by study codes (`vala001`, `yanta001`, …). The key linking codes to people is held by the research team and is not shared.

A second check for location, network, contact and date-of-birth fields was run on every released file after these steps.
