# Computation of Janmadivasa

Computes the civil (Gregorian) date on which a person's janma-tithi recurs in a given year, at a given place, using the Swiss Ephemeris in dṛk-gaṇita mode.

A janma-tithi is identified by three things: the lunar month (māsa), the fortnight (pakṣa, śukla or kṛṣṇa) and the lunar day (tithi, 1–15). Unlike a Gregorian birthday, this does not return to the same date each year. It moves earlier by about eleven days annually and jumps back when an intercalary month (adhika-māsa) intervenes. Worse, in any given year the tithi may be current at two sunrises, at one, or at none. So, naming the day to observe is an elaborate and not simple nirṇaya .

The notebook does nirṇaya-computation. It reports the observance date and rule that produced it. So, every result can be checked rather than trusted blindly.

---

## What it actually computes

Given the janma label (`masa`, `pakṣa`, `tithi`)  supplied directly, or derived from a birth date and time  and a target year and observance location, it returns the day on which the janma-tithi is to be observed that year, classified as one of three cases:

- **normal** — the tithi is current at exactly one sunrise that year, that day is taken.
- **vṛddhi** — the tithi is current at two consecutive sunrises; the correct day is chosen by the rules below.
- **kṣaya** — the tithi is so short it touches no sunrise, the day within which it falls is taken.

---

## Astronomical basis

**Tithi is ayanāṃśa-independent:** A tithi is the interval over which the Moon gains 12° on the Sun, i.e. a difference of two longitudes. Because the ayanāṃśa cancels in that difference, tithi instants are computed from tropical apparent longitudes and do not depend on the choice of ayanāṃśa.

**Māsa name &nakṣatra are sidereal:** The lunar month is named by the solar month in which its initial new moon falls (the saṅkrānti rule), and the nakṣatra is the Moon's sidereal position. Both depend on the ayanāṃśa, and the default here is true Citrāpakṣa (`swe.SIDM_TRUE_CITRA`). It is a single parameter and can be changed.

**Māsa scheme:** Amānta (month ending at the new moon) by default.  `scheme="purnimanta"` is available, and is handled by re-mapping the kṛṣṇa-pakṣa month name, since the two schemes differ only in how the dark fortnight is named.

**Observance is reckoned by udayavyāpinīL** the tithi prevailing at sunrise, computed for the observance location. Sunrise is the true topocentric sunrise (disc centre, with refraction), so the result is correct for the place where the day is actually being kept, which need not be the birthplace.

The default ephemeris is Moshier (`swe.FLG_MOSEPH`), which needs no external data files and is accurate to a few arcseconds for the Sun and Moon — far inside the tolerances that matter for 12° tithi boundaries and saṅkrānti instants. For exact agreement with a JPL-grade pañcāṅga, switch `EPH_FLAG` to `swe.FLG_SWIEPH` and set an ephemeris path.

---

## Khaṇḍatva-nirṇaya

For the two-sunrise (vṛddhi) case the notebook follows the vardhāpana-vidhi in Dharmasindhu.
When the janma-tithi spans two sunrises (i.e. it's vṛddhi), then

- If the janma-nakṣatra occurs on exactly one of the two dinas, that dina is grāhya. 
- If the janma-nakṣatra occurs on both or neither dinas, or is unknown then the udayavyāpinī is grāhya. If udayavyāpinī on both dinas, then the one in which tithi prevails for >=2 muhūrtas past udaya.

**Adhimāsa:** If the janma-māsa is itself an adhika-māsa, the observance is performed in the śuddha (nija) month, never in the adhika one. The recurrence therefore always targets the nija month; an `"Adhika …"` label is accepted and mapped accordingly.

**Kṣaya:** When the tithi touches no sunrise it is observed on the dina within which it falls, i.e., the day at whose sunrise the previous tithi was current and during which the kṣaya tithi both begins and ends. Certain observances (Ekādaśī, śrāddha) have their own kṣaya provisions and are not in scope here.

The scope of this notebook is the sunrise-anchored vardhāpana rule above. Observances governed by a different kāla, for instance Mahāśivarātri, which uses the niśītha (midnight) reckonin will legitimately differ by a day, and that is expected, not an error. The exact tithi start and end instants are returned so any other kāla rule can be applied independently.

---

## Installation

Requires Python 3.8+ and `pyswisseph`. The notebook installs it on first run if it is missing:

```python
try:
    import swisseph
except ImportError:
    %pip install -q pyswisseph
```

or install it yourself:

```
pip install -r requirements.txt
```

Open `janmatithi.ipynb` and run the cells in order. Sections 1–7 define the engine; sections 8–9 are the reference lists and the worked examples.

---

## Usage

There are two ways to specify the janma-tithi.

**You know the birth date and time:** The label and nakṣatra are derived from the birth instant. Note that the birth's latitude and longitude are *not* needed: tithi and nakṣatra are geocentric, fixed by the moment of birth alone. Only the birth time and the birth place's UTC offset enter.

```python
from datetime import datetime

BIRTH    = datetime(1996, 9, 20, 14, 30)   # birth date and local clock time
BIRTH_TZ = 5.5                             # birth place UTC offset, in hours
YEARS    = range(2024, 2030)
LAT, LON, TZ = 19.0760, 72.8777, 5.5       # target location: °N, °E, UTC offset (hrs)

for yr in YEARS:
    r = janmatithi_for_person(yr, LAT, LON, TZ, birth_local=BIRTH, birth_tz=BIRTH_TZ)
    print(f"{yr}: {r.observance_day:%a %d %b %Y}  ({r.masa} {r.paksha} {r.tithi_name})")
```

**You know the label but not the Gregorian birth date:** Pass the label directly; the birth year and time are not needed for the recurrence.

```python
for yr in range(2024, 2030):
    r = janmatithi_in_year(yr, 43.6532, -79.3832, -4.0,   # Toronto
                           masa="Bhadrapada", paksha="shukla", tithi=8,
                           janma_nakshatra="Mula")
    print(f"{yr}: {r.observance_day:%a %d %b %Y}")
```

The notebook's section 9 wires both of these into a pair of "data" cells (one per route) feeding a single compute cell: you edit only the data cell — the person, the place, the years — and re-run the compute cell unchanged.

---

## Inputs

**Observance location** — the place whose sunrise decides the day:
- `lat`, `lon` — latitude and longitude in degrees (north positive, east positive).
- `tz` — that place's offset from UTC, in hours (India `5.5`; UK `0`, or `1` in summer). This is a plain numeric offset with no daylight-saving logic; pass the offset that was actually in force on the target date.

**Year:**  one Gregorian year per call. The example cells loop over a range (`range`, list, or tuple) to produce several years at once.

**The janma-tithi:** either as a label (`masa`, `paksha` as `"shukla"`/`"krishna"`, `tithi` 1–15) or as a birth `datetime` plus the birth place's UTC offset, from which the label is derived.

**janma-nakṣatra (optional):**  a name such as `"Mula"` or its index 0–26. If omitted and a birth date was given, it is derived from the birth instant. If it is unavailable entirely, the two-sunrise case is settled by the udayavyāpinī rule alone.

---

## Output

Each call returns one `TithiResult`. The field to act on is `observance_day`; the rest record how it was decided.

| Field | Meaning |
|---|---|
| `observance_day` | the civil date (timezone-aware) on which to observe the janma-tithi that year |
| `status` | `"normal"`, `"vriddhi"` (tithi on two sunrises), or `"kshaya"` (on none) |
| `reason` | a short statement of which rule chose the day |
| `start_ut`, `end_ut` | exact begin and end of the tithi, as Julian Day (UT), for applying a different kāla rule |
| `masa`, `paksha`, `tithi`, `tithi_name` | the resolved label (the śuddha month, even for an adhika-born person) |
| `candidates` | per-sunrise diagnostics (one entry for normal/kṣaya, two for vṛddhi): `sunrise`, `nakshatra_at_sunrise`, `dina_nakshatras`, `nakshatra_yukta`, `tithi_persist_min` |

The function returns `None` only if the requested māsa does not occur in the target year.

`natal_pancanga(birth_local, tz_hours)` is also exposed. Given a birth instant it returns the `masa`, `paksha`, `tithi`, `tithi_name`, `janma_nakshatra`, `nakshatra_name` and the continuous tithi value.

---

## Accepted names

`masa` and `janma_nakshatra` accept either the name (exact, case-sensitive, in the romanisation below) or the index. Section 8 of the notebook prints both lists.

**Māsa** (0–11): Chaitra, Vaishakha, Jyeshtha, Ashadha, Shravana, Bhadrapada, Ashvina, Kartika, Margashirsha, Pausha, Magha, Phalguna. Prefix `"Adhika "` for an adhika-born person, e.g. `"Adhika Ashadha"`.

**Nakṣatra** (0–26): Ashvini, Bharani, Krittika, Rohini, Mrigashira, Ardra, Punarvasu, Pushya, Ashlesha, Magha, Purva Phalguni, Uttara Phalguni, Hasta, Chitra, Svati, Vishakha, Anuradha, Jyeshtha, Mula, Purva Ashadha, Uttara Ashadha, Shravana, Dhanishtha, Shatabhisha, Purva Bhadrapada, Uttara Bhadrapada, Revati.

**Tithi**: 1–15, where 15 is Pūrṇimā in śukla-pakṣa and Amāvāsyā in kṛṣṇa-pakṣa.

---

## Accuracy and validation

The amānta month-naming and the tithi instants were checked against well-known 2024 festival dates at New Delhi (amānta labels):

| Festival | Label | Computed |
|---|---|---|
| Ugādi | Chaitra śukla 1 | 9 Apr 2024 |
| Rāma Navamī | Chaitra śukla 9 | 17 Apr 2024 |
| Kṛṣṇa Janmāṣṭamī | Shravana kṛṣṇa 8 | 26 Aug 2024 |
| Guru Pūrṇimā | Ashadha śukla 15 | 21 Jul 2024 |
| Dīpāvalī (Lakṣmī Pūjā) | Ashvina kṛṣṇa 15 | 1 Nov 2024 |

Month boundaries were further checked across 1950–2070: every lunar month came out between 28 and 31 days, confirming the new-moon enumeration neither merges nor splits months. (The enumeration walks forward one synodic month at a time rather than stepping a fixed 29.53 days, since a fixed step drifts against the true synodic month of 29.27–29.83 days and can skip a new moon.)

For ritual use, results should still be confirmed against the pañcāṅga of one's own tradition, particularly the ayanāṃśa and the sunrise convention.

---

## Scope and limitations

- The rule implemented is the sunrise-anchored vardhāpana nirṇaya. Festivals using a different kāla (niśītha, aparāhṇa, and so on) are out of scope and will differ.

  `tz` is a bare UTC offset with no daylight-saving awareness. Longitude fixes the true sunrise instant; `tz` only relabels it to local clock time and selects the civil day, so a wrong offset mislabels the clock time but almost never changes the date.

- Positions are geocentric, as standard pañcāṅga is. Topocentric Moon parallax at birth (a sub-degree effect) is not applied, so the birthplace's latitude and longitude do not enter the natal tithi or nakṣatra.

- At very high latitudes the sunrise-based reckoning becomes unreliable, as sunrise itself can be undefined.



## Files

- `janmatithi.ipynb` — the engine and worked examples.
- `requirements.txt` — the single dependency, `pyswisseph`.
- `LICENSE`, `CITATION.cff` — licensing and citation metadata.

