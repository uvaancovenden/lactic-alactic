# lactic-alactic

Energy-system telemetry from **Assault AirBike** sessions in an 11-week MMA fight
camp (66 kg / 145 lb featherweight). The notebook turns raw bike numbers into
decision-grade metrics — and checks whether those numbers are physically
consistent with each other.

## Key findings

**1. The 74 kcal reading does not match the estimated watts.**
The 20/10 session logged 74 kcal, but the RPM-derived power (692 W → 442 W over
320 s of work) implies ~175 kJ of mechanical work ≈ **190 kcal** at 22% gross
efficiency. Burning 74 kcal for that much work would require **57% efficiency** —
impossible for a human (real range is 20–25%). So either the RPM→watt conversion
is ~2.6× too steep, or the bike's calorie counter is very conservative. Fix: trust
one calibrated source and log it.

**2. The "20/10 vs 10/45 efficiency" gap is a denominator artifact.**
`kcal / work-minute` divides 74 kcal by 5.3 min but 72 kcal by 1.5 min, because the
20/10 protocol packs 320 s of work into 8 min while 10/45 packs only 90 s. On the
honest denominator — whole session — both burn **~9 kcal/min** (9.25 vs 9.00).
The 48.0 vs 13.9 headline is pure denominator math.

**3. Power profile.** Peak ~1,150 W (17.4 W/kg) and a repeatable 950–1,000+ W floor
on 10/45; the 20/10 floor settles at 442 W (70 RPM) from minute 5 onward — that
floor is the number to raise with Zone 2 + Norwegian 4×4 work.

## Files

| File | Purpose |
|---|---|
| `cardio.csv` | Session log (actuals, phase breakdown, targets) |
| `cardio.ipynb` | Analysis notebook (executed, outputs embedded) |
| `1_mma_power_profile_wkg.png` | Relative power across energy systems |
| `2_burn_rate_denominators.png` | Session-minute vs work-minute burn rate |
| `3_lactic_decay_curve.png` | 8-minute 20/10 power decay |
| `4_energy_reconciliation.png` | Logged vs power-derived energy + implied efficiency |
| `requirements.txt` | Python dependencies |

## Reproduce

```bash
python -m pip install -r requirements.txt
python -m nbconvert --to notebook --execute --inplace cardio.ipynb
```

## Data dictionary

| Column | Meaning |
|---|---|
| `Record_Type` | `Actual_Session`, `Phase_Breakdown`, `Target_Benchmark` |
| `Energy_System` | Alactic / Lactic / Aerobic classification |
| `Protocol` | Work-to-rest structure (e.g. `20s_Work_10s_Rest`) |
| `Bodyweight_kg` | Athlete mass (66 kg) |
| `Session_Duration_min` | Wall-clock session time |
| `Total_Work_sec` | Seconds spent working (rest excluded) |
| `Peak_Watts` / `Sustained_Floor_Watts` | Estimated mechanical power (from RPM) |
| `Peak_Watts_Per_kg` / `Sustained_Watts_Per_kg` | Relative power |
| `Power_Dropoff_pct` | `(peak − floor) / peak × 100` |
| `Total_Kcal` | Bike-display energy |
| `Kcal_Per_Work_Min` | kcal per working minute |
| `Distance_km` | Bike distance |
| `Avg_HR_Target_BPM` | Heart-rate target |

## Assumptions

- Mechanical work (kJ) = watts × seconds / 1000
- Gross efficiency of cycling = 20–25% (midpoint 22%)
- 1 kcal = 4.184 kJ

## Limitations

- **n = 2 sessions, single trial each** — descriptive case study, no inference.
- **Watts are estimated from RPM**, not measured.
- **Calories come from the bike's own unknown formula.**
- **`Target_Benchmark` rows are aspirational**, not logged data.
- Phase splits are estimates with only four coarse points.
- Heart rate, distance and RPE are missing for the lactic session.

## Next steps

1. Calibrate power: log the bike's watt display directly, or back-calculate from kcal.
2. Log `Date`, `Total_Kcal`, `Distance_km`, `Avg_HR`, `Peak_HR`, `RPE` every session.
3. Always compare burn on `kcal / session-minute`; keep `kcal / work-minute` as a
   within-protocol intensity index only.
4. Chase the minute 5–8 floor from 442 W toward 530–580 W.
5. Progress alactic work to 3 blocks × (6 × 10 s / 35 s) with < 5–8% block-to-block
   drop-off and > 35 BPM 60-second HR recovery.
