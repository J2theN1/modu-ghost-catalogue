# MODU Ghost-Satellite Catalogue — GNSS Doppler Residual Observations

> **Erratum (2026-12-25):** most `GHOST_CANDIDATE` rows (1,018 of 1,323 in v1.0.0/v1.1.0; 1,427 of 1,746 in v1.2.0) come from a reference-list lookup fault, not from measured residuals. See [ERRATUM-2026-12-25.md](ERRATUM-2026-12-25.md) and [erratum-affected-obs-ids.csv](erratum-affected-obs-ids.csv). Row totals are unchanged.

**Frozen snapshot v1.2 · 2026-10-10T03:03:49Z → 2026-11-15T03:24:36Z ·
Freeze instant 2026-11-15T03:29:04Z · Frozen rows 3,750,149**

> Licence: **CC-BY-4.0** (canonical, byte-identical to v1.1.0's).
> Prior releases: v1.0.0 — 797,239 observations (frozen
> 2026-10-17T03:59:16Z; Zenodo DOI 10.5281/zenodo.23913862);
> v1.1.0 — 907,675 observations (span end 2026-10-21T06:29:31Z;
> Zenodo version DOI 10.5281/zenodo.23938721; concept DOI
> 10.5281/zenodo.23913861). v1.1.0 is described as superseded ONLY
> on the v1.2 release act. v1.2 Zenodo version DOI:
> 10.5281/zenodo.24238229 (record
> https://zenodo.org/records/24238229); concept DOI
> 10.5281/zenodo.23913861.

## What this is

3,750,149 per-epoch Doppler-residual observations of 103
GNSS satellites — GPS (32), GLONASS (24), BeiDou (31), Galileo (16) —
collected by a single consumer handset (Google Pixel 9) operating as
a receive-only GNSS observer in West Kelowna, British Columbia,
Canada, and scored on a local workstation against SGP4 predictions
from public CelesTrak TLEs.

Each row is one satellite at one epoch: the Doppler the receiver
measured, the Doppler the public orbit model predicted, the residual
between them, the satellite's elevation, and the pipeline's verdict
on that residual. (Carried from v1.1.0, unchanged.)

New in v1.2: the **per-epoch correction era** (Era 3, see the
correction-era table below) is a substantial share of the corpus —
1,619,559 rows (43.2%) — and the catalogue
is re-issued cumulative, all prior rows carried unchanged. This
snapshot freezes the catalogue at 2026-11-15T03:29:04Z. This
snapshot is complete and frozen. The catalogue itself continues to
grow; later snapshots are separate versions. The store itself is
live and still growing.

## Files (asset list — sizes/hashes are freeze-day)

| File | Contents | Size |
|---|---|---|
| `observations.csv.gz` | All 3,750,149 observation rows (CSV, gzip) | 76,477,910 bytes |
| `observations.parquet` | Same rows, Apache Parquet (zstd) | 88,920,212 bytes |
| `satellites.csv` | The 103-satellite catalogue table | 17,652 bytes |
| `MANIFEST.sha256` | SHA-256 of the three data files | — |
| `README.md` | This datasheet (final form) | — |
| `METHODS.md` | Methods (three-era statement) | — |
| `LICENSE` | CC-BY-4.0, byte-identical to v1.1.0's | — |

## Schema — `observations` (unchanged from v1.1.0; no era column)

| Column | Type | Meaning |
|---|---|---|
| `obs_id` | int | Row number in the source store (stable within this snapshot) |
| `timestamp` | ISO 8601 UTC | Epoch of the observation (see backfill caveat below) |
| `norad_id` | int | NORAD catalogue number of the satellite |
| `name` | text | Satellite name as mapped from CelesTrak (1,427 rows unmapped = empty) |
| `constellation` | text | GPS / GLONASS / BEIDOU / GALILEO |
| `svid` | int | Space-vehicle id within the constellation (PRN/slot) |
| `observed_doppler_hz` | float | Doppler measured by the receiver, Hz |
| `predicted_doppler_hz` | float | Doppler predicted from the TLE via SGP4, Hz |
| `residual_hz` | float | Magnitude of the Doppler residual, \|observed_doppler_hz − predicted_doppler_hz\|, Hz; the signed residual is recoverable as observed_doppler_hz − predicted_doppler_hz from the two columns above |
| `elevation_deg` | float | Satellite elevation at the observing site, degrees |
| `verdict` | text | Pipeline verdict (glossary below) |
| `notes` | text | Provenance: which CelesTrak group/date the mapping came from; flags backfilled rows and ghost candidates |

Schema dry-run verified pre-freeze (2026-11-07T07:39Z): the export
query in this exact column order executed cleanly on the live store
in LIMIT-1000 form to both CSV.gz and Parquet (zstd); see METHODS
§Export dry-run.

## Verdict glossary (counts are freeze-day)

| Verdict | Rows | Meaning (as implemented in the pipeline) |
|---|---|---|
| CONSISTENT | 3,225,866 | Residual within tolerance after the clock-bias solve (per-era solver; see eras) |
| LOW_ELEVATION | 451,066 | Epoch scored at low elevation, where geometry dominates the residual |
| STALE_TLE | 50,646 | Prediction rested on a stale TLE for that object |
| NEEDS_INVESTIGATION | 20,592 | Residual anomalous; class is chronic on a few objects |
| GHOST_CANDIDATE | 1,746 | Residual exceeds the ghost threshold — a flag for review, **not** a claim of an uncatalogued object |
| NEEDS_OBSERVATION | 233 | Predicted observable but not observed |

## Correction eras (the v1.2 addition — distinct from collection history)

Era is the era of **the run that scored the row**, not of the
measurement epoch; a row measured before a boundary but scored after
it carries the later era — era names the correction that produced
the persisted residual. Schema is unchanged: era is recoverable for
any row from its run via these published boundaries.

| Era | Name | Scoring runs (run_utc) | Rows (freeze-day) | Semantics, one line |
|---|---|---|---|---|
| 1 | scalar-window | < 2026-11-02T00:00:52.603949Z | 2,119,039 | One bias per 60-epoch window, absolute Hz, carrier-blind |
| 2 | fractional-window | 2026-11-02T00:00:52.603949Z → 2026-11-02T02:01:54.029929Z (8 runs) | 11,551 (closed stratum) | One fractional drift per window, applied per carrier |
| 3 | fractional-epoch | ≥ 2026-11-02T02:01:54.029929Z | 1,619,559 | Fractional fit per measurement epoch — 60 fits per window; intra-window wander removed at correction |

Per-era counts must sum exactly to 3,750,149 (freeze-day
cross-check #4 — met: 2,119,039 + 11,551 + 1,619,559 = 3,750,149).
**Freeze-day caution (found in WS-D probe):** the journal's direct
Era-1 sum is 2,119,111 — 72 rows MORE than the store remainder
2,119,039 (the Era-3 journal↔store cross-check is exact on the
reconciled basis). The 72 are reconciled by remainder labelling
(Era 1 = total − Era 2 − Era 3, all from the frozen store); no row
is dropped or double-counted.

## Coverage (freeze-day fields)

- **Span:** 2026-10-10T03:03:49Z → 2026-11-15T03:24:36Z, with a two-day
  collection gap Oct 18–19 (see Known limits #1)
- **Per day (UTC):** Oct 10: 1,475 · Oct 11: 95,300 · Oct 12: 148,249 ·
  Oct 13: 163,472 · Oct 14: 164,665 · Oct 15: 48,372 · Oct 16: 148,165 ·
  Oct 17: 27,541 · **Oct 18: 0 · Oct 19: 0 (handset dark)** ·
  Oct 20: 75,508 · Oct 21: 114,330 · Oct 22: 39,440 · Oct 23: 100,158 ·
  Oct 24: 124,648 · Oct 25: 119,840 · Oct 26: 120,776 · Oct 27: 117,669 ·
  Oct 28: 128,965 · Oct 29: 117,910 · Oct 30: 114,676 · Oct 31: 80,928 ·
  Nov 1: 68,389 · Nov 2: 129,771 · Nov 3: 114,417 · Nov 4: 166,312 ·
  Nov 5: 161,049 · Nov 6: 177,439 · Nov 7: 56,492 · Nov 8: 2,573 ·
  Nov 9: 125,281 · Nov 10: 134,843 · Nov 11: 158,619 · Nov 12: 150,304 ·
  Nov 13: 113,918 · Nov 14: 121,992 ·
  Nov 15: 16,663 (partial day — frozen at 03:29 UTC)
- **Per satellite:** max 55,754 (GPS BIII-9, NORAD 67588); min
  4,524 (BeiDou-2 IGSO-5, NORAD 37948); full table in `satellites.csv`
- **Observing site:** West Kelowna, BC, Canada, approx. 49.8°N,
  119.6°W (0.1° precision — see the precision note in `METHODS.md`)

## Known limits — read before citing

1. **Collection history (extended, not replaced).** Collection ran
   2026-10-10 → 2026-10-17, then stopped when the observing handset
   went dark (a staged OS update removed the rooted state the
   pipeline's phone-side element needs). The handset was restored
   on 2026-10-20 and collection resumed the same morning;
   **2026-10-18 and 2026-10-19 contain zero epochs** — the gap is a
   collection outage, not an absence of satellites. Collection has
   continued since, through the v1.2 freeze at
   2026-11-15T03:29:04Z. Between 2026-10-21 and the freeze, no UTC
   day is without epochs. One intra-day collection stall is on
   record in that window: the Doppler tracker wedged and no new
   epochs persisted from 2026-11-08T06:55:49Z until
   2026-11-09T05:34:03Z (≈22.6 h); both days still carry epochs
   (2026-11-08: 2,573; 2026-11-09: 125,281).
2. **Backfilled rows carry run-time timestamps.** 226,154 rows were
   backfilled on 2026-10-12 from the watch loop's verdict logs;
   their per-epoch times were not recorded at capture, so their
   `timestamp` is the ingest run's time. Every such row says so in
   `notes`. Live rows carry true per-epoch timestamps. Do not do
   sub-hour timing analysis on backfilled rows. (Share at freeze:
   6.0%; the absolute count is unchanged since
   v1.0.0 — no new backfills.)
3. **One receiver, one site.** Residuals include the handset's
   clock behaviour. The pipeline solves a clock bias before
   verdicts (per window in Eras 1–2, per epoch in Era 3); absolute
   residuals on single epochs should still be read with that in
   mind.
4. **Below-horizon epochs are included.** Elevations span
   −89.18° → +89.56°: the sweep scored predicted epochs
   regardless of visibility, which is what makes the LOW_ELEVATION
   class meaningful as a control population rather than an error.
5. **GHOST_CANDIDATE is a pipeline flag, not a discovery claim.**
   1,746 rows across
   37 NORAD ids where the residual exceeded
   the pipeline's threshold. Treat them as candidates for
   investigation — the file's own verdict name says exactly that,
   no more. (The id set stood at 36 through the 2026-11-07
   pre-freeze probe; one further id entered the class in Era 3
   before this freeze.)
6. **Names are mapping products.** Satellite names/PRNs come from
   CelesTrak group files on the dates recorded in `notes`,
   cross-checked against public slot tables (GLONASS) and a
   validated SVID table (Galileo). 1,427 rows
   have an empty `name` (unmapped at ingest); `norad_id` is the
   reliable key.
7. **Eleven satellites absent from the v1.1 resumed era** — the
   v1.1.0 datasheet's Known limit #7 (re-acquired 3 · C06
   attribution gap fixed · BeiDou duty-pattern 3 + M7 re-observed ·
   M1 residual unexplained · C07/C09/C10 never above the 10° mask)
   is carried in the v1.1.0 package and stands for that snapshot.
   For this snapshot, the per-satellite absence check from the
   frozen `satellites.csv` (`last_seen` per NORAD) finds one
   satellite with no Era-3 rows: COSMOS 2460 (GLONASS, NORAD
   36402), last seen 2026-10-28T16:26:49Z. The other 102
   satellites all carry Era-3 rows.

## Provenance

Source store: `observations.db` (SQLite), the ghost-sat pipeline's
canonical store in the `modu-rf-lab` repository (tools/ghost-sat),
on the Legion workstation. This snapshot was frozen from the live
store by consistent online backup at 2026-11-15T03:29:04Z, and all
figures in this datasheet were recomputed from the frozen copy and
the exported files — not copied from earlier records. v1.1.0's
datasheet figures (907,675 observations) were the same catalogue at
its second freeze; v1.0.0's (797,239) at its first.

*Datasheet note (checklist step 5): the Oct 28 datasheet addendum
belongs to the v1.0.0 Zenodo deposit; it does NOT ride v1.2 unless
Jason separately rules a refreshed addendum in.*
