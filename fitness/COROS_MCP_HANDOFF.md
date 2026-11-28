# COROS MCP integration: technical handoff for data-model design

Prepared 2026-11-28 from this project's working session, its transcript, and the files in this repository. Audience: the engineer (Gemini) designing the database and data model for the endurance-running analytics and adaptive-coaching system. This is a documentation artifact only. No code, integration, or deployment was changed to produce it.

## Evidence legend

Every claim below carries one of these tags.

| Tag | Meaning |
|---|---|
| **[OBS]** | Observed directly: the tool was called and the raw response is preserved in the session transcript (Oct 15 – Nov 23, 2026), or the property was measured from the 47 stored FIT files. |
| **[OBS-S]** | Observed before Oct 15, 2026. The session was compacted then; only a written summary of the outcome survives, not the raw payload or exact error text. |
| **[SCHEMA]** | Taken from the tool's published JSON schema/description as loaded into the session. Not independently verified by a call. |
| **[NAME]** | Only the tool name was seen in the connector's tool registry. No schema, no call. |
| **[INF]** | Inference from observed data. Stated with the reasoning; verify before relying on it. |

Raw evidence used: 115 COROS tool calls in the transcript window (16 distinct tools), 47 FIT files (196,554 one-second records, 7.9 MB) in `fitness/data/fit/`, the CSV ledgers in `fitness/data/`, and the analysis code in `fitness/model.py`.

---

## 1. Executive summary

- The COROS MCP connector exposes **35 tools** (names seen in the registry). **16 were exercised with raw responses preserved**, about 6 more were used before the transcript window, and **13 were never called**.
- **Nearly every read tool returns human-readable text, not JSON.** The MCP result is a JSON string literal whose content is formatted prose (headings, `Key: value` lines, unit-suffixed numbers like `5.94 km`, `34:28`, `8h 11min`). Only `queryActivityLapData` returned structured JSON. Training-plan and scheduled-workout tools return text with an embedded `Course JSON: {...}` blob. Any ingestion layer must parse text, and the format is not versioned.
- **The highest-fidelity source is the FIT file** (`downloadActivityFitFiles`): 1 Hz records with HR, speed, distance, GPS, altitude, cadence, step length, stance time, vertical oscillation and ratio, running power, plus laps, session, events, device info and a COROS developer field ("Effort Pace"). Everything per-second should come from FIT, not from the summary tools.
- **Daily physiology is available as one value per day**, keyed by local calendar date: resting HR, sleep summary, nightly HRV assessment (plus a ~10-minute in-sleep HRV series), recovery %, and short/long-term training load. VO2max, threshold pace, running level and race predictions are **current snapshots only**. No history endpoint was observed, so history exists only where the project polled and stored it.
- **Identifiers:** activities have an 18-digit `labelId` (treat as string; 64-bit). It is the only stable activity key observed. Training plans have an 18-digit Plan ID, library workouts an 18-digit Workout ID, and scheduled items a small `idInPlan` that is **not unique** (the same number appeared for a plan workout and a standalone workout on different days). FIT download file names stopped matching `labelId` mid-session.
- **Sport-type codes differ between tools** (activity records use 100/101/102/103/104/201/301/402…, workout builders use 1/2/4/5, the workout library filter uses 1–5). A mapping table is required.
- **Operational reality:** data appears only after the watch syncs to the phone app; "today" returns `No data` or a zero placeholder until then and fills in later. The connector disconnected and reconnected many times, and authentication expired twice (Oct 23 and Nov 23), at which point every call returned an auth error. Wrist optical HR is unreliable in the cold (dropouts, cadence lock), which matters for any HR-driven metric.

---

## 2. MCP tool inventory

### 2.1 Status overview

| # | Tool | Purpose | Status |
|---|---|---|---|
| 1 | `querySportRecords` | List activities in a date range with summary fields | **[OBS]** 14 calls |
| 2 | `downloadActivityFitFiles` | Download raw FIT file(s) | **[OBS]** 11 calls (by `labelId`); bulk by date failed **[OBS-S]** |
| 3 | `queryActivityLapData` | Lap/split tables for one activity (JSON) | **[OBS]** 2 calls |
| 4 | `getActivityDetail` | Activity detail | **[OBS-S]** used; payload not retained |
| 5 | `queryRestingHeartRate` | Daily resting HR | **[OBS]** 14 calls |
| 6 | `querySleepHrv` | Nightly HRV assessment and in-sleep HRV series | **[OBS]** 14 calls |
| 7 | `querySleepOverview` | Daily sleep summary | **[OBS]** 11 calls |
| 8 | `queryRecoveryStatus` | Current recovery % | **[OBS]** 8 calls |
| 9 | `queryTrainingLoadAssessment` | Daily short/long-term load and ratio | **[OBS]** 5 calls |
| 10 | `queryFitnessAssessmentOverview` | VO2max, running level, threshold pace, race predictions | **[OBS]** 4 calls |
| 11 | `queryTrainingSchedule` | Calendar of scheduled workouts | **[OBS]** 2 calls |
| 12 | `queryTrainingPlanDetails` | Day-by-day plan with Course JSON | **[OBS]** 1 call |
| 13 | `updateTrainingPlan` | Edit plan days | **[OBS-S]** worked early; later refused (see §6) |
| 14 | `createTrainingPlan` | Create a plan | **[OBS-S]** [INF] the plan reports `Type: mcp`, so it was created through this tool |
| 15 | `queryWorkoutLibrary` | List saved workout templates | **[OBS]** 2 calls |
| 16 | `scheduleWorkout` | Put a library workout on a date | **[OBS]** 9 calls |
| 17 | `createScheduledWorkout` | Create a new workout directly on a date | **[OBS]** 14 calls |
| 18 | `queryScheduledWorkoutDetails` | Read one scheduled workout | **[OBS]** 2 calls |
| 19 | `updateScheduledWorkout` | Replace one scheduled workout | **[OBS]** 1 call |
| 20 | `createSingleWorkout` | Create a library template | [SCHEMA]-level references only; whether it was called pre-window is unknown |
| 21 | `queryWorkoutDetails` | Read a library template | [NAME]; referenced in other tools' descriptions |
| 22 | `updateWorkoutDetails` | Edit a library template | [NAME]; referenced in other tools' descriptions |
| 23 | `queryTrainingPlanLibrary` | List plans with execution/editable flags | [NAME]; referenced in plan-tool descriptions |
| 24 | `queryCustomActivityLapData` | Metrics for an arbitrary time window in an activity | [NAME]; referenced in `querySportRecords` description |
| 25 | `analyzeActivityDetail` | Unknown (analysis of an activity) | [NAME] |
| 26 | `queryActivityFitFileDownloadUrls` | Unknown (likely signed URLs for FIT) | [NAME] |
| 27 | `queryAvgHeartRate` | Unknown (average HR, likely daily) | [NAME] |
| 28 | `queryDailyHealthData` | Unknown (daily wellness) | [NAME] |
| 29 | `queryHealthCheckTimeSeries` | Unknown (health-check series) | [NAME] |
| 30 | `queryStressLevel` | Unknown (stress) | [NAME] |
| 31 | `queryStressTimeSeries` | Unknown (stress series) | [NAME] |
| 32 | `queryMenstruationCycles` | Cycle tracking | [NAME]; not relevant to this athlete |
| 33 | `queryDevices` | Device list | [NAME] |
| 34 | `queryUserInfo` | Athlete profile | [NAME] |
| 35 | `uploadRouteFile` | Upload a route file | [NAME]; appeared in the registry in November |

The registry was re-sent many times across reconnections, and `uploadRouteFile` and `analyzeActivityDetail` appear in noticeably fewer of those listings than the other tools [OBS, counted from the transcript], i.e. the tool surface changed during the month. Do not assume the tool surface is fixed.

### 2.2 Tool details (exercised tools)

General result envelope for every tool **[OBS]**: the MCP result content is a single text item. For all tools except `queryActivityLapData` it is a **JSON string literal** (starts and ends with `"`, contains escaped `\n`) wrapping formatted text. Parse order: JSON-decode the string, then parse the text.

#### `querySportRecords`
- **Purpose:** activity list with summary fields.
- **Parameters [SCHEMA]:** the schema marks all ten as required: `startDate`, `endDate` (yyyyMMdd), `sportTypeCodes` (int array; `[65535]` = all), `minDistanceKm`, `maxDistanceKm`, `minDurationMinutes`, `maxDurationMinutes`, `maxAveragePace` (e.g. `"5:30"`), `locationKeyword`, `limit` (default 20). The description calls most of them optional and says the range defaults to the last 7 days.
- **What worked [OBS]:** passing `0` for numeric filters and `""` for string filters means "no filter". Ranges of 1 day to 20 days worked. `limit: 80` on a 20-day window returned all 22 records. No cursor or page token exists; the only paging control is `limit` plus date range.
- **Return [OBS]:** text. Header `Sport Records — <start> to <end> (<n> records)`, then numbered blocks, **newest first**:
  - `<n>. <Sport name> — <local date yyyy-mm-dd>`
  - `Location: <text>`: the workout name if the activity was started from a scheduled workout, otherwise `<City> <Sport>` (e.g. "City Run", "City Track Run"). Not a geographic field.
  - `Start Coordinates: <lat>, <lon>` (decimal degrees, 6 dp). **Absent for indoor activities.**
  - `Time Window: startTimestamp=<unix s> | endTimestamp=<unix s>` (UTC epoch seconds; spans **elapsed** time including pauses).
  - `Duration: <M:SS or H:MM:SS>`: **timer (moving) time**, not elapsed. Verified: track run Duration 52:17 = FIT `total_timer_time` 3137 s, while the time window spans 5,333 s.
  - `Distance: <x.xx> km` or `<n> m` (**unit switches with magnitude**; swim showed `496 m`).
  - `Average Pace: <M:SS> /km` for runs; `Average Speed: <x.x> km/h` for hikes; for open-water swim the label says `/km` but the value (`1:57`) is **per 100 m** [INF: 496 m in 9:38 is 1:57/100 m].
  - `Avg HR: <n> bpm | Calories: <n> kcal`.
  - `LabelId: <18 digits> | SportType: <code>`.
  - Strength records: `Duration: 15:51 | Sets: 9` then a **stray line break** before `| Avg HR`. No distance.
  - Indoor cycling: `Duration: 26:04` then a stray break, no distance, no pace.
  - Empty range: the whole response is `"No sport records found from <start> to <end>."`
- **Not returned:** training load per activity, elevation, cadence, power, max HR, device. Those come from FIT or lap data.

#### `downloadActivityFitFiles`
- **Parameters [SCHEMA]:** either `labelId` + `sportType` (one activity), or `startDate`/`endDate` (yyyyMMdd) with optional `sportType`; `limit` default 5, max 10.
- **Behavior [OBS]:** returns an instruction paragraph plus a resource reference `coros://activity-fit-files/<name>.fit` with `Binary content (application/octet-stream, <size>KB)`, which the MCP client saved to a local file. Sizes 80–568 KB observed.
- **Quirk [OBS]:** through Oct 27 the resource name was `<labelId>.fit`. From Nov 16 it became `<different 18-digit id>_<10 hex chars>.fit` (e.g. labelId `…110529` downloaded as `…561494_8d8acc894d.fit`). **The file name is not a reliable key; key the file by the `labelId` you requested.**
- **Bulk by date range [OBS-S]:** failed earlier in the session; downloading one `labelId` at a time was the reliable path. Exact error text was not retained. Five single-activity downloads issued in parallel succeeded **[OBS]**.

#### `queryActivityLapData`
- **Parameters [SCHEMA]:** `labelId`, `sportType` (both required).
- **Return [OBS]:** **real JSON** (the only read tool that returns JSON). Structure in §5.2. Column labels are in Chinese; use `name`, not `label`.

#### `queryRestingHeartRate`
- **Parameters [SCHEMA]:** `days` (optional, default 7). **[OBS]** `days: 21` worked.
- **Return [OBS]:** `Resting Heart Rate — Last <n> days`, then lines `<yyyy-mm-dd>: <n> bpm` or `<yyyy-mm-dd>: No data`, newest first. **Some dates are omitted entirely** rather than shown as `No data` (a 7-day request listed 11-16, 11-15, 11-12, 11-11, 11-10 and skipped 11-13 and 11-14).

#### `querySleepHrv`
- **Parameters [SCHEMA]:** `startDate`, `endDate`, `days` (schema marks all required; `days` max 7 for "recent days" queries; explicit dates take priority). **[OBS]** an explicit 13-day range (Oct 28 – Nov 9) worked and returned 13 days despite the max-7 note.
- **Date semantics [SCHEMA + OBS]:** dates are **wake-up days**: the value for D comes from the night ending on the morning of D.
- **Return [OBS]:** two sections.
  - `HRV Assessment`: per day `HRV Avg: <n> ms — <Normal|Above normal|Below normal|Low>`, `Normal Range: <lo> - <hi> ms`, `Baseline: <n> ms`; or `No data`.
  - `Sleep HRV Time Series`: per day, lines `timestamp=<unix s>, timezone=<int>, hrv=<n> ms, status=<int>, confidence=<int>`; or `no official sleep HRV value for this day; raw HRV points omitted.`
  - `timezone` is in **15-minute units** [INF]: `-24` (UTC−6) until Oct 31, `-28` (UTC−7) from Nov 1, matching the end of US daylight saving time (America/Denver zone).
  - `confidence` ranges 82,828–100,000 [INF: a fraction ×100,000]. `status` was always `4`; meaning unknown.
  - Series cadence: mostly 600 s, with some 900 s gaps; 31–69 points per night (median 39) **[OBS]**. A few points appear after the main sleep window (likely naps or a later short sleep).
  - The tool description instructs: use the official daily assessment, do not recompute the daily value from raw points.

#### `querySleepOverview`
- **Parameters [SCHEMA]:** `days`, `startDate`, `endDate`, all optional. Dates are wake-up days.
- **Return [OBS]:** per day: `Sleep Score`, `Daily Sleep: <h>h <m>min (incl. naps)`, `Main Sleep (asleep)`, `Main Sleep Period (incl. awake)`, `Sleep metrics scope: daily`, `Deep/Light/REM/Awake Ratio: <n>%`, `Awake Time: <n> min`, `Awake Count (>5 min): <n>`, `Main Sleep Window: <local datetime> - <local datetime>` (**no timezone**), `Naps Total`, optional `Naps Period` and `Nap Window`.
- Before sync: `Sleep detail for this day is not available yet.` or `Sleep Score: 0`. The 0 later became 84 for the same date **[OBS]**.
- No stage-by-stage hypnogram was returned.

#### `queryRecoveryStatus`
- **Parameters:** none.
- **Return [OBS]:** `Recovery: <n>%`, `Level: <text>` (seen: "Heavy training allowed", "Moderate training recommended", "Fresh"), `Estimated Full Recovery: <n>h`. **Current snapshot only; no date, no history.**

#### `queryTrainingLoadAssessment`
- **Parameters [SCHEMA]:** `days` (optional, default 7).
- **Return [OBS]:** per day: `Comment: <Optimized|Maintaining|Performance>` (other values may exist), `Short-Term Load: <int>`, `Long-Term Load: <int>`, `Load Ratio: <float, 2 dp>`. COROS's own load units (not TRIMP, not TSS).

#### `queryFitnessAssessmentOverview`
- **Parameters:** none.
- **Return [OBS]:** `VO2max: <int>`, `Running Level: <int>`, `Threshold Pace: <M:SS> /km`, `5 km / 10 km / Half Marathon / Marathon Prediction: <H:MM:SS or MM:SS>`. **Snapshot, no timestamp.**
- **Precision loss [OBS]:** the COROS app showed Running Level 92.5 and 89.9 (athlete screenshots); the tool returned integers (93, 90).

#### `queryTrainingSchedule`
- **Parameters [SCHEMA]:** `startDate`, `endDate` (yyyyMMdd), optional; defaults to the current Mon–Sun week; single day = same start and end.
- **Return [OBS]:** per item: date, name, either `Standalone workout (scheduled from the workout library)` or `Plan ID: <18 digits>`, `idInPlan`, and for runs `Distance`, `Estimated Time`, `Load: <n> TL`; for strength only `Estimated Time`. Includes edit hints. The description asks that Plan ID and idInPlan not be shown to the user.

#### `queryTrainingPlanDetails`
- **Parameters [SCHEMA]:** `planId` (decimal string, required), `startDay`, `endDay` (yyyyMMdd; window max 28 days).
- **Return [OBS]:** text header (name, overview, `Status`, `Type: mcp`, `Plan Score: -1`, `Dates`, `Weeks`, `Editable via MCP: yes|no` with reason), a periodization table, then per day `Day <dayNo> - <date>`, `Course <k> [<status>, score <x>]`, `Course: <name>`, `Course JSON: {...}`. Courses that cannot be represented exactly carry `Not losslessly expressible via MCP.` and repeated `Degradation:` lines.

#### `createScheduledWorkout`, `updateScheduledWorkout`, `scheduleWorkout`, `queryScheduledWorkoutDetails`, `queryWorkoutLibrary`
- **createScheduledWorkout [SCHEMA + OBS]:** `date` (yyyyMMdd, today to today+90 in the athlete's COROS timezone) and `course` (Course JSON, §4.6). Running, cycling and trail running only (course `sportType` 1, 2, 5). Returns the new `idInPlan` and lists other workouts on that day. Observed `idInPlan` values increase monotonically (39 → 61).
- **updateScheduledWorkout [SCHEMA + OBS]:** full replacement of the course by `date` + `idInPlan`. Refused for completed workouts.
- **scheduleWorkout [SCHEMA + OBS]:** `workoutId` (18-digit string) + `date`. Works for any library sport, **including strength**, which cannot be created through MCP. Will not add a duplicate of the same workout on the same day.
- **queryScheduledWorkoutDetails [OBS]:** returns status (`completed`), estimated time, distance, `Load: <n> TL`, `Editable via MCP`, and the Course JSON.
- **queryWorkoutLibrary [OBS]:** `Total workouts`, then per item name, `[Sport] [custom|official|mcp]`, `Workout ID`, `Estimated Time`, `Sets`, `Created`/`Updated` (local datetime, no timezone). Filters: `sportType` (1 run, 2 bike, 3 swim, 4 strength, 5 trail), `courseType`.

---

## 3. Data availability matrix

| Category | Status | Source and notes |
|---|---|---|
| Athlete profile / demographics | **Not investigated** | `queryUserInfo` never called. Mass, resting/max HR and LTHR bands are maintained by hand in `fitness/data/athlete.json`. |
| Activity list and summaries | **Confirmed** | `querySportRecords` (text). Runs, track, trail, indoor run, hike, strength, indoor cycling, open-water swim all observed. |
| Activity detail (beyond summary) | **Confirmed via FIT and laps; partial via API** | FIT has everything per-second. `getActivityDetail` was used pre-window but its payload was not retained; `analyzeActivityDetail` and `queryCustomActivityLapData` not called. |
| High-resolution heart rate | **Confirmed** | FIT `heart_rate`, 1 Hz while the timer runs. Wrist optical; known dropouts and cadence lock in the cold. |
| Pace and speed | **Confirmed** | FIT `enhanced_speed` (m/s, 1 Hz); laps `avgPace` (s/km), `avgSpeedV2` (km/h ×100); summary pace text. |
| Distance and duration | **Confirmed** | FIT cumulative `distance` (m), session/lap timer and elapsed times (s); summary Duration (timer). |
| GPS and elevation | **Confirmed** | FIT `position_lat/long` (semicircles), `enhanced_altitude` (m); summary start coordinates. Indoor activities have no GPS. |
| Running cadence and stride | **Confirmed** | FIT `cadence` (**strides/min**; ×2 for steps/min), `step_length` (mm), `stance_time` (ms), `vertical_oscillation` (mm), `vertical_ratio` (%); laps carry the same in different units. Accelerometer-based; reliable even when HR is not. |
| Running power | **Confirmed** | FIT `power` (W, 1 Hz), `accumulated_power`; laps `avgPower`. Wrist power. `formPower` and `legStiffness` return 0 [INF: need an accessory]. |
| Grade-adjusted / effort pace | **Partial** | FIT developer field "Effort Pace" (m/s) in 37 of 47 files; laps `adjustedPace` (s/km) seen on the race file only. |
| Training load and intensity | **Partial** | Daily short/long-term load and ratio (`queryTrainingLoadAssessment`). Planned per-workout `Load: <n> TL` on scheduled items. **Actual per-activity COROS load not observed** in any response. |
| VO2max and threshold | **Partial** | Snapshot only (`queryFitnessAssessmentOverview`). History exists only from the project's own polling (8 rows). |
| Recovery / fatigue | **Partial** | `queryRecoveryStatus` snapshot with no date. |
| Sleep | **Confirmed (daily summary)** | `querySleepOverview`. No stage time series. |
| HRV | **Confirmed** | Nightly assessment plus ~10-min in-sleep series (`querySleepHrv`). |
| Resting heart rate | **Confirmed** | Daily (`queryRestingHeartRate`). |
| Daily wellness (steps, stress, health check, avg HR) | **Not investigated** | `queryDailyHealthData`, `queryStressLevel`, `queryStressTimeSeries`, `queryHealthCheckTimeSeries`, `queryAvgHeartRate` never called. |
| Training plans and workout structures | **Confirmed (read and write)** | Plans, schedule, library, scheduled-workout CRUD. Strength workouts: schedule only, no create/edit. |
| Device information | **Partial** | FIT `file_id`/`device_info`: manufacturer `coros`, product 812, product_name "COROS APEX 2". `queryDevices` never called. |
| Temperature | **Partial** | FIT lap/session `avg_temperature` (°C, watch sensor, skin-influenced). Lap `bodyTemperature` returns 0. |
| Strength session content | **Partial** | Summary gives duration, sets, avg HR only. Exercise names are available via lap data for strength per the tool description [SCHEMA], not tested. |
| Route files | **Not investigated** | `uploadRouteFile` never called. Routes were handled as GPX files outside COROS. |

---

## 4. Field-level data dictionary

### 4.1 Activity summary (`querySportRecords`, parsed from text)

| Field (as printed) | Type after parsing | Unit / format | Notes |
|---|---|---|---|
| sport name (block title) | string | e.g. "Outdoor Run", "Track Run", "Indoor Run", "Hike", "Strength", "Indoor Cycling", "Open Water Swim" | Human label; use `SportType` code as the key. |
| date (block title) | date | local yyyy-mm-dd | Athlete's COROS timezone. |
| Location | string | free text | Workout name or "<City> <Sport>". Not coordinates. |
| Start Coordinates | lat, lon | decimal degrees | Absent indoors. Sensitive. |
| startTimestamp / endTimestamp | int | Unix seconds, UTC | Elapsed window including pauses. |
| Duration | int seconds after parsing | `M:SS` or `H:MM:SS` | Timer time. |
| Distance | float | `km` or `m`, printed unit varies | Normalize to metres. |
| Average Pace / Average Speed | float | `M:SS /km`, or km/h for hikes | Swim value is per 100 m despite the label. |
| Avg HR | int | bpm | Wrist optical. |
| Calories | int | kcal | |
| Sets | int | count | Strength only. |
| LabelId | string (18 digits) | | Activity key. Do not store as float. |
| SportType | int | see §4.7 | |

### 4.2 Lap data (`queryActivityLapData`, JSON)

Top level: `source` (string, "activityDetail"), `labelId` (string), `sportType` (int), `mode` (int; 8 outdoor run, 20 track), `subMode` (int; 1), `columns` (array of `{name, label}`; labels in Chinese), `lapGroups` (array), `sportDataDetails` (array; empty in both calls).

`lapGroups[]`: `type` (int), `lapDistance` (int, **centimetres**), `fastLapIndexList` (int array, **0-based** index of the fastest lap), `laps` (array).

Group `type` values observed [INF from distances]: `10` = per-mile splits computed by COROS (lapDistance 160934 cm), `2` = laps as recorded by the watch (auto-lap at 1 mile, 160930 cm), `11` = 5-mile splits (804672 cm), `12` = 10-mile splits (1609344 cm; only on the 3.8 h race), `-1` = whole activity.

`laps[]` fields:

| Field | Unit [INF where noted] | Verification |
|---|---|---|
| lapIndex | 1-based int | |
| distance | cm | 160930 = 1609.30 m |
| time | s (timer) | matches FIT lap `total_timer_time` |
| totalLength | s, cumulative | on the `-1` row it is **elapsed** time (13796.89 vs timer 13788.21) |
| avgPace | s/km | 330.35 s/km = 3.027 m/s = FIT lap avg_speed ✓ |
| avgSpeedV2 | km/h ×100 | 1089.75 = 10.8975 km/h = 3.027 m/s ✓. **On the `-1` total row the value does not follow this convention** (373.78 for a 2.675 m/s average); meaning unknown |
| vertSpeed | m/h, net vertical | 102 m gain in 563 s → 652; reported 651.71 ✓ [INF] |
| avgPower | W | |
| avgHr, maxHr | bpm | |
| groundTime | ms | matches FIT avg_stance_time |
| groundBalance | % | always 0.0 (no data) |
| avgCadence, maxCadence | steps/min | FIT stores strides/min; here already doubled. Type-10 and type-2 rows disagree for the same mile (181 vs 175) |
| strideRatio | vertical ratio ×10 | 86 = 8.6 % (FIT avg_vertical_ratio 8.6) ✓ |
| strideHeight | mm, vertical oscillation | 86 = FIT 86 mm ✓ |
| avgStrideLength | cm | 102 = FIT avg_step_length 1020 mm ✓ |
| formPower, legStiffness, bodyTemperature | | always 0 |
| elevGain, totalDescent | m | |
| adjustedPace | s/km, grade-adjusted | present only on the race file (sportType 100); absent on track |
| groundReactionForce, groundContactAngle | | declared in `columns` but **never present in any lap object** |

The `-1` total row omits `avgPace` and `formPower` and zeroes `groundTime`, `strideRatio`, `strideHeight`.

### 4.3 FIT file (measured across 47 files)

Message types present in every file: `file_id`, `developer_data_id`, `device_info`, `activity`, `event`, `record`, `field_description` (when the developer field exists), `lap`, `session`. Events observed are only `timer start` / `timer stop_all` pairs (252 each across the set).

`record` (1 Hz while the timer runs; median interval 1.0 s, 99.9 % of intervals exactly 1 s):

| Field | Unit | Present in | Notes |
|---|---|---|---|
| timestamp | UTC datetime | 47/47 | |
| activity_type | enum ("running") | 47/47 | |
| distance | m, cumulative | 47/47 | |
| heart_rate | bpm | 47/47 | wrist optical |
| enhanced_speed / speed | m/s | 47/47 | duplicates |
| enhanced_altitude / altitude | m | 47/47 | duplicates |
| position_lat / position_long | semicircles (int32) | 47/47 | null when no fix; 414 nulls in the 3.8 h race |
| cadence | **strides/min** (FIT unit "rpm") | 47/47 | ×2 for steps/min |
| step_length | mm | 47/47 | |
| power | W | 47/47 | |
| accumulated_power | W·s (cumulative) | 47/47 | |
| stance_time | ms | 43/47 | |
| vertical_oscillation | mm | 43/47 | |
| vertical_ratio | % | 43/47 | |
| Effort Pace (developer field, float32) | m/s | 37/47 | COROS grade/effort-adjusted pace |

`lap` fields: start_time, timestamp, total_timer_time, total_elapsed_time, total_distance, total_calories, sport, sub_sport (e.g. "track"), avg/max/min_heart_rate, avg/max (enhanced_) speed, avg/max_running_cadence (strides/min), avg_step_length (mm), avg_power, avg_stance_time, avg_stance_time_percent (always 0), avg_vertical_oscillation, avg_vertical_ratio, total_ascent/descent (m), avg_temperature (°C), message_index, Effort Pace.

`session` adds total_strides and avg_stance_time_balance (always 0). On the race file, session "Effort Pace" equaled the first lap's value exactly; treat session-level Effort Pace as suspect.

`activity` carries both `timestamp` (UTC) and `local_timestamp`; the difference gives the UTC offset at recording time (−6 h in October). `activity.type` was `auto_multi_sport` on most files and `manual` on the race file.

Laps per file: 410 across 47 files (~9 per file). File-level `time_created`, `serial_number`-type fields and `developer_data_id.application_id` exist and should be treated as identifiers.

### 4.4 Daily physiology (parsed from text)

| Metric | Fields | Units | Key |
|---|---|---|---|
| Resting HR | value or "No data" | bpm | local date |
| Sleep HRV daily | avg, status label, range low/high, baseline | ms | wake-up date |
| Sleep HRV series | epoch timestamp, timezone (15-min units), hrv, status, confidence (÷100000) | ms | epoch |
| Sleep overview | score; daily/main/period durations; deep/light/REM/awake %; awake min; awake count; main window start/end (local, no tz); naps | min, % | wake-up date |
| Training load | comment, short-term, long-term, ratio | COROS load units | local date |
| Recovery | percent, level text, hours to full | %, h | **no key: snapshot at query time** |
| Fitness assessment | VO2max, running level (integer, rounded), threshold pace, 4 race predictions | ml/kg/min, index, s/km, s | **no key: snapshot at query time** |

### 4.5 Plans and schedule identifiers

| Identifier | Format | Scope | Notes |
|---|---|---|---|
| Plan ID | 18-digit decimal string | per plan | Keep as text to preserve 64-bit precision. The tool asks that it not be shown to the user. |
| Workout ID | 18-digit decimal string | per library template | |
| idInPlan | small int as string | per scheduled item | **Not globally unique**: `26` was both a plan workout (Oct 21) and a standalone workout (Oct 19). Use (date, idInPlan) or (planId, dayNo, index). |
| dayNo | int, 0-based from plan start | per plan | |

### 4.6 Course JSON (workout structure)

From the schemas and the payloads written and read in the session:

- Course: `courseName`, `courseDescription`, `sportType` (1 run, 2 cycling, 4 rest in plans, 5 trail), `sections[]`, optional `dayNo` in plans.
- Section: `sectionType` (1 warm-up, 2 training, 3 recovery, 4 cool-down), `targetType` (1 distance m, 2 time s, 3 climb m, 4 free/lap-button), `targetValue` (int), `intensityType` (1 HR, 2 pace s/km, 3 % effort threshold pace, 4 power W), and exactly one intensity format: `sectionIntensity` (zone), `intensityPercentStart/End`, or `intensityValueStart/End` (bpm, s/km, or W).
- Interval group: `intervalGroup: true`, `repeats` (1–20), `sets[]` of plain sections (sectionType 2 or 3 only); no nesting.
- Strength: `strengthBodypart` must stay null; strength courses cannot be created through MCP.

### 4.7 Sport-type codes (three different code systems)

| Context | Codes observed or documented |
|---|---|
| Activity records, FIT download, lap data | 100 outdoor run, 101 indoor run, 102 trail run, 103 track run, 104 hike, 201 indoor bike, 301 open-water swim, 402 strength; 65535 = all [OBS]. The full list is in the `querySportRecords` description [SCHEMA]. |
| Course `sportType` (plans, scheduled workouts) | 1 running, 2 cycling, 4 rest, 5 trail running [SCHEMA + OBS] |
| Workout library filter | 1 running, 2 cycling, 3 swimming, 4 strength, 5 trail running [SCHEMA + OBS] |

---

## 5. Sanitized real payload examples

Sanitization: 18-digit IDs → `<id18>`, coordinates → `<lat>, <lon>`, place names → `<City>`, long description text shortened with `…`. Everything else is verbatim, including whitespace conventions shown as `\n` where the raw value was a JSON string.

### 5.1 `querySportRecords` (raw result is a JSON string; decoded text shown)

```text
Sport Records — 2026-10-15 to 2026-10-16 (2 records)
========================

1. Indoor Run — 2026-10-16
   Location: Easy 3
   Time Window: startTimestamp=1792158459 | endTimestamp=1792160847
   Duration: 34:28 | Distance: 5.94 km
   Average Pace: 5:48 /km | Avg HR: 129 bpm | Calories: 289 kcal
   LabelId: <id18> | SportType: 101

2. Track Run — 2026-10-15
   Location: <City> Track Run
   Start Coordinates: <lat>, <lon>
   Time Window: startTimestamp=1792067024 | endTimestamp=1792072357
   Duration: 52:17 | Distance: 10.74 km
   Average Pace: 4:52 /km | Avg HR: 150 bpm | Calories: 809 kcal
   LabelId: <id18> | SportType: 103
```

Other real record shapes (decoded):

```text
1. Open Water Swim — 2026-10-18
   Location: <City> Open Water
   Start Coordinates: <lat>, <lon>
   Time Window: startTimestamp=1792335867 | endTimestamp=1792336445
   Duration: 9:38 | Distance: 496 m
   Average Pace: 1:57 /km | Avg HR: 92 bpm | Calories: 91 kcal
   LabelId: <id18> | SportType: 301

3. Hike — 2026-10-17
   Location: <City> Hike
   Start Coordinates: <lat>, <lon>
   Time Window: startTimestamp=1792260169 | endTimestamp=1792262332
   Duration: 36:02 | Distance: 3.24 km
   Average Speed: 5.4 km/h | Avg HR: 128 bpm | Calories: 298 kcal
   LabelId: <id18> | SportType: 104

10. Strength — 2026-10-13
   Location: Strength
   Time Window: startTimestamp=1791899270 | endTimestamp=1791900220
   Duration: 15:51 | Sets: 9
 | Avg HR: 78 bpm | Calories: 116 kcal
   LabelId: <id18> | SportType: 402

1. Indoor Cycling — 2026-10-26
   Location: Easy spin 25 min
   Time Window: startTimestamp=1793059663 | endTimestamp=1793061319
   Duration: 26:04
 | Avg HR: 114 bpm | Calories: 177 kcal
   LabelId: <id18> | SportType: 201
```

Empty result (raw, including the JSON-string quotes):

```text
"No sport records found from 2026-10-19 to 2026-10-19."
```

### 5.2 `queryActivityLapData` (real JSON; trimmed to the first lap of each group, columns list shortened)

Race file, sportType 100. In the full response `laps` had 23, 23, 5, 3 and 1 entries, and `columns` had 25 entries.

```json
{
 "source": "activityDetail",
 "labelId": "<id18>",
 "sportType": 100,
 "mode": 8,
 "subMode": 1,
 "columns": [
  {"name": "lapIndex", "label": "圈数"},
  {"name": "distance", "label": "距离"},
  {"name": "time", "label": "时间"}
 ],
 "lapGroups": [
  {"type": 10, "lapDistance": 160934, "fastLapIndexList": [10],
   "laps": [{"lapIndex": 1, "distance": 160934, "time": 479.88, "totalLength": 479.88, "avgPace": 298.18, "avgSpeedV2": 1207.32, "vertSpeed": 112.52, "avgPower": 279, "avgHr": 153, "maxHr": 169, "groundTime": 202, "groundBalance": 0.0, "avgCadence": 181, "maxCadence": 208, "strideRatio": 77, "strideHeight": 85, "avgStrideLength": 111, "formPower": 0, "legStiffness": 0, "elevGain": 31.0, "totalDescent": 16.0, "bodyTemperature": 0, "adjustedPace": 277}]},
  {"type": 2, "lapDistance": 160930, "fastLapIndexList": [10],
   "laps": [{"lapIndex": 1, "distance": 160930, "time": 479.76, "totalLength": 479.76, "avgPace": 298.12, "avgSpeedV2": 1207.57, "vertSpeed": 112.55, "avgPower": 272, "avgHr": 153, "maxHr": 169, "groundTime": 202, "groundBalance": 0.0, "avgCadence": 175, "maxCadence": 208, "strideRatio": 77, "strideHeight": 85, "avgStrideLength": 115, "formPower": 0, "legStiffness": 0, "elevGain": 32.0, "totalDescent": 17.0, "bodyTemperature": 0, "adjustedPace": 282}]},
  {"type": 11, "lapDistance": 804672, "fastLapIndexList": [1],
   "laps": [{"lapIndex": 1, "distance": 804672, "time": 2368.16, "totalLength": 2368.16, "avgPace": 294.3, "avgSpeedV2": 1223.24, "vertSpeed": 98.81, "avgPower": 279, "avgHr": 158, "maxHr": 169, "groundTime": 207, "groundBalance": 0.0, "avgCadence": 178, "maxCadence": 211, "strideRatio": 80, "strideHeight": 89, "avgStrideLength": 114, "formPower": 0, "legStiffness": 0, "elevGain": 173.0, "totalDescent": 108.0, "bodyTemperature": 0, "adjustedPace": 274}]},
  {"type": 12, "lapDistance": 1609344, "fastLapIndexList": [0],
   "laps": [{"lapIndex": 1, "distance": 1609344, "time": 4702.46, "totalLength": 4702.46, "avgPace": 292.2, "avgSpeedV2": 1232.03, "vertSpeed": -38.27, "avgPower": 271, "avgHr": 158, "maxHr": 169, "groundTime": 208, "groundBalance": 0.0, "avgCadence": 178, "maxCadence": 214, "strideRatio": 80, "strideHeight": 90, "avgStrideLength": 115, "formPower": 0, "legStiffness": 0, "elevGain": 278.0, "totalDescent": 328.0, "bodyTemperature": 0, "adjustedPace": 275}]},
  {"type": -1, "lapDistance": 3688962, "fastLapIndexList": [1],
   "laps": [{"lapIndex": 1, "distance": 3688962, "time": 13788.21, "totalLength": 13796.89, "avgSpeedV2": 373.78, "vertSpeed": 17.2, "avgPower": 216, "avgHr": 142, "maxHr": 170, "groundTime": 0, "groundBalance": 0.0, "avgCadence": 153, "maxCadence": 214, "strideRatio": 0, "strideHeight": 0, "avgStrideLength": 105, "legStiffness": 0, "elevGain": 729.0, "totalDescent": 663.0, "bodyTemperature": 0, "adjustedPace": 361}]}
 ],
 "sportDataDetails": []
}
```

The track-session call (sportType 103) returned `mode: 20`, groups of type 11, 10, 2 and -1, and the same lap keys **without** `adjustedPace`.

### 5.3 `querySleepHrv` (decoded; series truncated after 3 of 20+ points)

```text
Sleep HRV — 2026-10-16
========================
Note: dates are wake-up days (each value comes from the night that ended that morning).

HRV Assessment — Last 1 days
========================

2026-10-16:
  HRV Avg: 96 ms — Above normal
  Normal Range: 76 - 92 ms
  Baseline: 84 ms

Sleep HRV Time Series — Last 1 days
========================

2026-10-16:
  timestamp=1792130990, timezone=-24, hrv=75 ms, status=4, confidence=100000
  timestamp=1792131890, timezone=-24, hrv=76 ms, status=4, confidence=100000
  timestamp=1792132490, timezone=-24, hrv=70 ms, status=4, confidence=100000
```

No-data variants (decoded):

```text
2026-10-19:
  No data

No sleep HRV time series data found in the last 1 days.
```
```text
2026-11-10: no official sleep HRV value for this day; raw HRV points omitted.
```

### 5.4 `querySleepOverview` (decoded)

```text
Sleep Overview
========================
Note: each record below is dated by its wake-up day.

2026-10-25
Sleep Score: 89
Daily Sleep: 10h 53min (incl. naps)
Main Sleep (asleep): 10h 1min
Main Sleep Period (incl. awake): 10h 21min
Sleep metrics scope: daily
Deep Sleep Ratio: 13%
Light Sleep Ratio: 56%
REM Ratio: 28%
Awake Ratio: 3%
Awake Time: 20 min
Awake Count (>5 min): 0
Main Sleep Window: 2026-10-24 22:10 - 2026-10-25 08:31
Naps Total (asleep): 52 min
Naps Period (incl. awake): 57 min
Nap Window: 2026-10-25 22:59 - 2026-10-25 23:56
```

Not yet synced:

```text
2026-10-19
Sleep detail for this day is not available yet.
```

### 5.5 `queryRestingHeartRate` (decoded)

```text
Resting Heart Rate — Last 4 days
========================

2026-10-26: No data
2026-10-25: 53 bpm
2026-10-24: 48 bpm
2026-10-23: 48 bpm
```

### 5.6 `queryTrainingLoadAssessment`, `queryRecoveryStatus`, `queryFitnessAssessmentOverview` (decoded)

```text
Training Load Assessment
========================

2026-10-16
Comment: Maintaining
Short-Term Load: 109
Long-Term Load: 114
Load Ratio: 0.95
```
```text
Recovery Status
========================

Recovery: 93%
Level: Heavy training allowed
Estimated Full Recovery: 7h
```
```text
Fitness Assessment Overview
========================

VO2max: 56
Running Level: 93
Threshold Pace: 3:55 /km
5 km Prediction: 18:38
10 km Prediction: 38:26
Half Marathon Prediction: 1:24:55
Marathon Prediction: 2:56:21
```

### 5.7 `downloadActivityFitFiles` (decoded; local path shortened)

```text
Returned raw FIT file(s). If the client can parse FIT files, use the actual parsed data from the file(s) for downstream analysis. …
[Resource from COROS at coros://activity-fit-files/<id18>_<10hex>.fit] Binary content (application/octet-stream, 315.7KB) saved to …/tool-results/mcp-COROS-blob-<ts>-<rand>.bin
```

### 5.8 FIT record and lap (decoded with fitdecode; GPS redacted)

```text
record: timestamp=2026-10-24 13:49:56+00:00, activity_type=running, position_lat=<int32 semicircles>, position_long=<int32 semicircles>,
        distance=10409.5 m, heart_rate=162 bpm, enhanced_altitude=1668.0 m, altitude=1668.0 m, enhanced_speed=3.8 m/s, speed=3.8 m/s,
        cadence=91 rpm (strides/min), power=287 W, accumulated_power=839712, stance_time=209.0 ms, vertical_oscillation=87.0 mm,
        vertical_ratio=7.0 %, step_length=1240.0 mm, Effort Pace=3.80 m/s
lap:    start_time=2026-10-15 12:23:44+00:00, total_timer_time=531.64 s, total_elapsed_time=531.64 s, total_distance=1609.3 m,
        total_calories=123, sport=running, sub_sport=track, max/min/avg_heart_rate=155/85/143, avg_temperature=27 C,
        enhanced_avg_speed=3.027 m/s, avg_running_cadence=89 strides/min, avg_step_length=1020.0 mm, avg_power=229 W,
        avg_stance_time=239.0 ms, avg_stance_time_percent=0.0, avg_vertical_oscillation=86.0 mm, avg_vertical_ratio=8.6 %
activity: timestamp=2026-10-15 12:23:44+00:00, local_timestamp=2026-10-15 06:23:44, total_timer_time=3137.02 s, type=auto_multi_sport
device_info / file_id: manufacturer=coros, product=812, product_name=COROS APEX 2
```

### 5.9 Write-side examples

`createScheduledWorkout` request (real; description shortened):

```json
{"date": "20261021",
 "course": {"courseName": "Strides after the easy 4", "courseDescription": "…", "sportType": 1,
  "sections": [
   {"sectionType": 1, "targetType": 1, "targetValue": 400, "intensityType": 1, "intensityValueStart": 115, "intensityValueEnd": 140},
   {"intervalGroup": true, "repeats": 4, "sets": [
     {"sectionType": 2, "targetType": 2, "targetValue": 20, "intensityType": 2, "intensityValueStart": 210, "intensityValueEnd": 225},
     {"sectionType": 3, "targetType": 2, "targetValue": 60, "intensityType": 1, "intensityValueStart": 100, "intensityValueEnd": 140}]},
   {"sectionType": 4, "targetType": 1, "targetValue": 400, "intensityType": 1, "intensityValueStart": 115, "intensityValueEnd": 140}]}}
```

Response (decoded):

```text
Workout created on 20261021: Strides after the easy 4 (Running).
Other workouts already scheduled for this day:
- Easy 4 (Running; from a training plan)
idInPlan: 39
To change this workout later, use queryScheduledWorkoutDetails then updateScheduledWorkout with this date and idInPlan. …
```

`queryScheduledWorkoutDetails` (decoded, trimmed):

```text
Scheduled Workout Detail
========================
Date: 2026-10-20
idInPlan: 43
Name: Atomic Track Club — race week (skip the set)
Sport: Running
Source: Standalone workout (scheduled from the workout library)
Status: completed
Estimated Time: 45:17
Distance: 7.85 km
Load: 55 TL
Overview: …
Editable via MCP: no
  Reason: This scheduled workout is already completed and cannot be modified.
The course JSON below is a partial result; do not infer that a section had no intensity target just because its intensity fields are absent.
Course JSON: {"courseName":"…","courseDescription":"…","sportType":1,"sections":[{"sectionType":1,"targetType":1,"targetValue":3219,"intensityType":1,"intensityValueStart":120,"intensityValueEnd":145},{"intervalGroup":true,"repeats":4,"sets":[…]},{"sectionType":4,"targetType":1,"targetValue":2414,"intensityType":1,"intensityValueStart":120,"intensityValueEnd":145}]}
```

### 5.10 Examples not available

No raw payload exists in the preserved record for: `getActivityDetail`, `updateTrainingPlan`, `createTrainingPlan` (used before the transcript window), or for any of the 13 never-called tools. **No examples are given for them.**

---

## 6. Integration behavior and limitations

### 6.1 Reliable calls [OBS]
- `querySportRecords` with all ten parameters supplied, using `0` and `""` as "no filter".
- `downloadActivityFitFiles` one `labelId` at a time (parallel single downloads also worked).
- `queryRestingHeartRate` (`days` up to 21 tested), `querySleepHrv` with explicit start/end (13-day range tested), `querySleepOverview`, `queryTrainingLoadAssessment`, `queryRecoveryStatus`, `queryFitnessAssessmentOverview`.
- `createScheduledWorkout`, `scheduleWorkout`, `updateScheduledWorkout` (on not-yet-completed workouts).
- Up to 7 COROS calls issued in parallel without throttling. **No rate limit was observed**; none is documented.

### 6.2 Failures and refusals

| Situation | Message or behavior |
|---|---|
| Expired authorization (all tools, Nov 23) [OBS] | `Client authentication credentials missing, expired, or identity mismatched. Diagnostic advice: Verify COROS App login status, or confirm whether the current App account aligns with the MCP authorized account.` |
| Connector needing re-authorization (Oct 23) [OBS] | Tools vanished from the session and the host reported that the server required authentication; the athlete reconnected through the claude.ai connector settings. |
| Training plan edited in the COROS app [OBS] | `Editable via MCP: no` / `Reason: This plan's dates were changed outside MCP and no longer match its MCP metadata. Adjust the plan in the COROS app or recreate it via MCP.` and `Modification unavailable: do not call updateTrainingPlan with this Plan ID.` Edits had worked earlier [OBS-S]. |
| Course not representable [OBS] | `Not losslessly expressible via MCP.` plus repeated `Degradation: distance/elevation value is not a whole number of meters.` and `This day cannot be safely copied for whole-day replacement; do not update this day via MCP.` (A race course built with one section per mile at 1609.344 m.) |
| Completed scheduled workout [OBS] | `Editable via MCP: no` / `Reason: This scheduled workout is already completed and cannot be modified.` |
| FIT bulk download by date range [OBS-S] | Failed; exact error not retained. Workaround: per-`labelId` downloads. |
| Cool-down section over 8,000 m [OBS-S] | Rejected by validation in a plan/workout write; worked around by making the final segment a training section (type 2). Exact error not retained. |
| Strength workouts [SCHEMA + OBS-S] | Cannot be created or edited through MCP (`strengthBodypart` must be null); existing library strength workouts can be scheduled. |
| Moving or deleting scheduled items [SCHEMA] | Not supported; must be done in the COROS app. The athlete deleted a week of items in the app and the session recreated them. |

### 6.3 Format and unit inconsistencies [OBS]
- Text output, not JSON, for most reads; text layout differs per sport (strength and cycling lines contain a stray newline before `| Avg HR`).
- Distance unit switches between `km` and `m`; swim pace printed `/km` but is per 100 m.
- Lap API units differ from FIT units for the same quantity (cm vs mm vs m; steps/min vs strides/min; vertical ratio ×10; speed as km/h ×100).
- Running Level is rounded to an integer in the MCP output.
- `groundReactionForce` and `groundContactAngle` are declared as columns but never populated; several metrics are constant 0.
- The `-1` total row in lap data has missing keys and an `avgSpeedV2` that does not follow the per-lap convention.

### 6.4 Time and timezone [OBS]
- Activity epochs and HRV epochs are UTC seconds. Dates in all daily tools are the athlete's local calendar date (America/Denver), and sleep/HRV use **wake-up dates**.
- HRV series carry a `timezone` offset in 15-minute units that changed from −24 to −28 at the end of daylight saving (Nov 1).
- Sleep windows and library created/updated times are local wall-clock strings with no offset.
- The agent's own clock ran on UTC, which caused a real date error on Oct 22 (the agent assumed "Friday" at 6 pm local Thursday). Any pipeline must resolve "today" in the athlete's timezone.
- FIT `activity.local_timestamp` gives the offset at recording time.

### 6.5 Synchronization and completeness [OBS]
- Nothing appears until the watch syncs to the phone app. Same-day queries returned `No sport records found`, `No data`, `Sleep detail … not available yet`, or `Sleep Score: 0`; the same dates filled in later (RHR 2026-10-26 `No data` → `47 bpm`; sleep score `0` → `84`).
- No retroactive change to a finalized value was seen across repeated pulls of the same dates (RHR, HRV average and baseline, training load, sleep score). The sample is small.
- Days are missing when the watch was not worn overnight (several RHR/HRV gaps in November), and the RHR list sometimes omits dates instead of printing `No data`.
- Activity-data quality issues originate on the device: a watch left running after a hike or strength session (a 2:10:31 strength record with 4 sets; a hike that included a drive), a run whose watch stopped at 263 m, and a morning run that the platform matched to an evening scheduled workout, marking it completed.

### 6.6 Duplicates and identity [OBS]
- No duplicate activity records were returned within a query.
- `idInPlan` repeats across sources (see §4.5).
- The FIT resource name changed format and no longer embeds the `labelId`.
- Separate watch recordings of one session (e.g. a workout plus a cool-down recorded as a second activity, Nov 10 and Nov 15) appear as two activities with different `labelId`s.

### 6.7 Connection behavior [OBS]
- The connector dropped and re-registered many times during the session; tool availability came and went, and the set of listed tools changed. Clients must tolerate transient "tool unavailable" states and retry after reconnect.
- Authorization is OAuth held by the claude.ai connector. The agent never saw tokens and cannot re-authorize; the athlete must reconnect in connector settings or re-open the COROS app.

### 6.8 Workarounds used in this project
- Parse text with regexes into CSV ledgers (`fitness/data/*.csv`); keep FIT files as the per-second source.
- Download FITs one at a time and rename them by date and description; key by `labelId`.
- Build VO2max/threshold history by polling the snapshot weekly.
- A scheduled weekly routine re-pulls the last 7 days every Monday, which also back-fills days that synced late.
- A bad CSV value (a comma inside an activity name) silently broke the downstream model from Oct 26 to Nov 16 because errors were suppressed. Ingestion must validate and surface parse errors.

---

## 7. Data integrity and synchronization considerations

1. **Late-arriving data is normal.** Placeholders (`No data`, score 0) must be stored as "not yet available", not as values, and must be overwritten when real values arrive. Re-pull a trailing window (at least 7 days) on every sync.
2. **Snapshots have no timestamps.** Recovery and fitness-assessment values must be stamped with the fetch time by the ingester, and the history kept, because the source keeps none.
3. **Text parsing is brittle.** Store the raw response verbatim with the parser version used; reparse when formats change.
4. **Identity:** `labelId` for activities; (`planId`, `dayNo`, course index) for plan items; (`date`, `idInPlan`) for standalone scheduled items; `workoutId` for templates. Never trust FIT file names for identity.
5. **Units must be normalized on ingest** with the original value and unit retained (see the unit matrix in §4).
6. **HR quality flags** are needed at sample and activity level: wrist optical HR dropped out or locked to cadence in cold conditions on several sessions, and athlete-reported "HR was wrong" events exist in the notes.
7. **Manual corrections exist and must be represented as overlays**: trimmed durations for watches left running, notes like "watch stopped at 263 m", and excluded activities (a dog walk removed from the load model at the athlete's request). Keep the source record untouched and store the correction separately with author and reason.
8. **Local date vs UTC:** store UTC instants plus the athlete timezone and the local date used by the platform; daily metrics are keyed by local or wake-up date and cannot be derived from UTC alone.
9. **Plan state can change outside the integration** (app edits, deletions, auto-completion by matching a different activity). Sync must detect and reconcile, not assume the last write is current.

---

## 8. Database design requirements

These are requirements, not a technology choice.

### 8.1 Entities and natural keys

| Entity | Natural key | Cardinality |
|---|---|---|
| Athlete | internal id; COROS account binding | 1 now; design for many |
| Device | manufacturer + product (+ serial if retained) | few per athlete |
| Activity | `labelId` (string) | ~1–2 per day |
| Activity source file (FIT) | `labelId` + content hash | 1 per activity, possibly re-downloaded |
| Lap / split | (`labelId`, source = FIT or API, group type, lapIndex) | ~5–50 per activity; the API returns several overlapping split sets |
| Activity sample (1 Hz) | (`labelId`, UTC timestamp) | 700–14,000 per activity |
| Event (timer start/stop) | (`labelId`, timestamp, type) | ~10 per activity |
| Daily metric | (athlete, metric, local date) | ~6 metrics per day |
| Intra-night HRV point | (athlete, UTC timestamp) | 30–70 per night |
| Snapshot metric (VO2max, threshold, predictions, running level, recovery) | (athlete, metric, fetched_at) | 1 per poll |
| Training plan | Plan ID | few |
| Plan day / course | (Plan ID, dayNo, course index) | ~1–3 per day |
| Workout template | Workout ID | tens |
| Scheduled workout | (date, idInPlan) | ~1–3 per day |
| Course structure | nested sections and interval groups | tree per course |
| Derived analytics | (athlete, metric, date or `labelId`, model version) | daily and per activity |
| External context (weather, routes, manual notes, nutrition, strength log) | source-specific | daily or per event |

Relationships: athlete 1–N activities; activity 1–N samples, laps, events, files; activity 0–1 linked scheduled workout (COROS can auto-link, sometimes wrongly); plan 1–N days 1–N courses; template 1–N scheduled instances; athlete 1–N daily metrics and snapshots.

### 8.2 Data shapes the store must handle
- **High-frequency regular time series:** 1 Hz activity samples with ~18 channels, many nullable per sample (GPS gaps, altitude gaps, sensor dropouts).
- **Irregular series:** in-sleep HRV every ~10–15 min with gaps; timer-paused gaps of up to ~30 min inside activities (largest measured gap 1,769 s).
- **Daily scalars:** RHR, HRV daily assessment (value, range, baseline, label), sleep summary (≈15 fields), training load (3 numbers + label).
- **Point-in-time snapshots:** recovery and fitness assessment, which need ingest timestamps.
- **Activity summaries:** from both the list API and FIT session; they must be reconcilable and can differ slightly.
- **Hierarchical documents:** course and plan structures (nested, versioned, editable outside the system).
- **Binary blobs:** FIT files, 30–580 KB each, kept permanently as the source of truth.
- **Raw text payloads:** every tool response, verbatim, with request parameters, fetch time and parser version.

### 8.3 Units and normalization
- Store canonical SI-style units (m, s, m/s, bpm, W, mm, ms, %), plus the original value and unit string for audit.
- Required conversions are listed in §4: cm→m (lap distance), km/h×100→m/s, s/km→m/s, strides/min→steps/min, vertical ratio ×10→%, semicircles→degrees, `M:SS`/`H:MM:SS`/`Xh Ymin` strings→seconds, `km` or `m` strings→metres, per-100 m swim pace.
- Keep both COROS-native metrics (COROS load, Effort Pace, adjusted pace) and project-derived metrics (TRIMP, CTL/ATL/TSB, Strava-2017 GAP, critical speed, efficiency factor, decoupling, durability) as separate, labeled series. **The project rule is that grade adjustment uses the Strava 2017 model, never Minetti.**

### 8.4 Provenance, versioning, corrections
- Every stored value needs: source (COROS tool name or FIT, manual, derived), fetched_at, source record id, parser or model version.
- Late fills and corrections must not destroy history: keep prior values or a change log, because placeholders become values and athletes correct records.
- Manual overrides (trimmed duration, excluded activity, flagged HR) are separate records that reference the source record.
- Derived metrics must be recomputable from stored raw data, and tagged with the model version (the current model is `fitness/model.py`, Banister TRIMP with HR rest 47 and max 192, CTL τ42 / ATL τ7).

### 8.5 Schema evolution
- The connector's tool set changed during one month, the FIT developer field appeared in only 37 of 47 files, and lap columns declared fields that never appeared. The store must accept **new metrics without schema migration**, e.g. a metric-catalog plus long/narrow value storage, or a document field for unrecognized keys, alongside typed columns for core fields.
- Sport-type code systems need a mapping table, since three systems coexist.

### 8.6 Access patterns the analytics already use
- Per-activity full-resolution scans (best efforts, critical speed fits, decoupling, durability by 30-minute block, 100 m grade chunks).
- Rolling daily aggregates over 7, 28, 42 days and 5-week baselines.
- Cross-activity queries by HR band, altitude band and date window (e.g. "pace at HR 150 for long runs under 7,000 ft in the last 7 weeks").
- Weekly reporting and race-week projections.

---

### 8.7 Data volume and sampling

#### 8.7.1 Measured (47 FIT files, Aug 2025 – Nov 2026, single athlete)

| Quantity | Value |
|---|---|
| Total records | 196,554 |
| Total FIT bytes | 7.9 MB |
| Records per activity | min 744, median 3,139, max 13,789 |
| Bytes per activity | min 32 KB, median 120 KB, max 581 KB |
| Bytes per record (FIT, compressed binary) | ~42 |
| Sampling | 1 Hz while the timer runs (median interval 1.0 s; 99.9 % of intervals exactly 1 s); no samples while paused |
| Channels per record | up to 18 (17 standard + 1 developer field) |
| Laps per activity | ~9 average (410 / 47) |
| Timer start/stop pairs | ~5 per activity average (252 / 47) |
| In-sleep HRV points | 31–69 per night (median 39), mostly 600 s spacing |
| Text response sizes | 55 B – 40 KB (largest: a 13-day HRV series); lap JSON 7.6–23 KB; plan detail 8.5 KB |
| Activities logged (runs only, `activities.csv`) | Aug 29, Sep 37, Oct 35, first half of Nov 12 |

#### 8.7.2 Estimates [INF]
- **Daily:** 1–2 activities ≈ 3,000–8,000 samples × 18 channels ≈ 50–150 k values; plus ~40 HRV points and ~6 daily scalars.
- **Monthly:** ~35–45 activities (runs plus strength, bike, swim), ~100–200 k samples, ~4–8 MB of FIT, ~1,200 HRV points, ~180 daily scalars. Peak blocks at 70–76 mi/week would sit at the top of that range.
- **Yearly:** ~1.5–2.5 M samples and ~50–100 MB of FIT per athlete, before any decompressed or derived storage. Decompressed long-format storage would be roughly 10–30× the FIT size depending on representation.
- **Retention:** keep raw FIT and raw API text indefinitely (they are the only way to recompute derived metrics and were needed to reconstruct history here). Daily metrics and snapshots indefinitely (long baselines, year-over-year). Derived series can be recomputed, so they may be versioned and pruned.

---

## 9. Outstanding unknowns

1. Payload shapes for the 13 never-called tools, especially `queryDailyHealthData`, `queryStressTimeSeries`, `queryHealthCheckTimeSeries`, `queryAvgHeartRate`, `queryDevices`, `queryUserInfo`, `queryCustomActivityLapData`, `analyzeActivityDetail`, `queryActivityFitFileDownloadUrls`, `queryTrainingPlanLibrary`, `queryWorkoutDetails`.
2. The `getActivityDetail` payload (used, not retained). It may contain per-activity COROS training load and aerobic/anaerobic effect, which were not seen elsewhere.
3. Whether any endpoint returns **history** for VO2max, threshold, running level, recovery, or race predictions.
4. Rate limits, maximum date spans and maximum `limit` for each list tool; behavior beyond 21 days (RHR) and 20 days (activities).
5. Meaning of HRV series `status` and exact `confidence` scale; full list of HRV status labels, load comments and recovery levels.
6. Meaning of `avgSpeedV2` on the lap `-1` total row; whether `lapGroups` types beyond 2, 10, 11, 12, -1 exist; what `mode`/`subMode` encode.
7. Whether finalized daily values are ever revised by COROS after the fact (not observed in a small sample).
8. Whether FIT file content for a `labelId` can change after first download (e.g. after an edit or trim in the app), given the resource name change.
9. Exact error text for bulk FIT download and the 8,000 m cool-down limit.
10. Strength-session detail (exercises, reps, loads) via `queryActivityLapData` with a strength sport type, which the tool description claims but was never tested.
11. Behavior with multiple devices, multiple athletes, or a re-paired account ("identity mismatched" appears in the auth error).

---

## 10. Recommendations for Gemini

1. **Treat FIT as the system of record for activities**, and the list/lap APIs as indexes and cross-checks. Store FIT blobs permanently, keyed by `labelId` and content hash.
2. **Design a raw landing zone** that keeps every MCP response verbatim (text or JSON) with request parameters, fetch time and connector state, then parse into typed storage in a separate, re-runnable step. The text formats are unversioned and will change.
3. **Model three time grains explicitly**: 1 Hz activity samples, irregular intra-day series (HRV, later stress), and daily/snapshot scalars. They have different keys (UTC instant vs local date vs fetch time) and different volumes.
4. **Make "not yet available" a first-class state** and support upsert-with-history for late-arriving and corrected values.
5. **Carry provenance and version on every value** (source tool, fetch time, parser version, model version, manual override reference).
6. **Plan for an open metric catalog** so new COROS fields, developer fields, and new tools can be stored without migrations; keep the core channels typed for query speed.
7. **Include mapping tables** for sport-type codes (three systems), lap group types, status/level labels and unit conversions.
8. **Represent training plans and workouts as versioned trees** linked to calendar dates, with reconciliation against COROS state, because the app can edit, delete, or auto-complete them outside the system.
9. **Store timezone context**: UTC instants, the athlete's IANA timezone over time, and the platform's local or wake-up date for daily metrics.
10. **Add data-quality flags** at sample, lap and activity level (HR dropout or cadence lock, watch-left-running, GPS gaps, indoor), and keep athlete-reported corrections as overlays.
11. **Before finalizing the model, run a short discovery pass** on the 13 untested tools and `getActivityDetail` to resolve items 1–3 in §9. That is the largest remaining risk to the schema.

---

### Appendix A: Project files referenced

| Path | Content |
|---|---|
| `fitness/data/fit/*.fit` | 47 COROS FIT files (raw activity data) |
| `fitness/data/activities.csv` | 116 activity rows parsed from `querySportRecords` (date, label_id, sport, name, duration_s, distance_m, avg_hr, kcal, altitude_ft) |
| `fitness/data/rhr.csv`, `hrv.csv` | Daily RHR (93 rows) and HRV assessment (38 rows: hrv_ms, baseline_ms, range_lo, range_hi, status) |
| `fitness/data/coros_assessment.csv` | 8 polled snapshots of VO2max, running level, threshold, predictions, load |
| `fitness/data/daily.csv`, `runs.csv` | Derived daily load model and per-FIT metrics |
| `fitness/data/athlete.json` | Manually maintained athlete parameters |
| `fitness/model.py`, `fitness/report.md` | Analytics code and generated report |
| `strength-log.md`, `nutrition-log.md` | Manually maintained ledgers outside COROS |
| `canyonlands-2026/weather/` | Open-Meteo forecast pulls (non-COROS context data) |
