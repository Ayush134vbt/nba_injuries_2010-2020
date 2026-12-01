## Data cleaning log

### Stage 1: Inspection
- Raw data: 27,105 data rows (27,106 including header), 5 columns: Date, Team, Acquired, Relinquished, Notes.
- Rows with a name in Acquired: 9,542. Rows with a name in Relinquished: 17,560. Their sum (27,102) is 3 short of the row count; explained in Stage 2.
- Date range: 3 Oct 2010 to 6 Oct 2020. Dates are stored as real Excel dates (27,105 rows have a date, matching the row count) and display in d/m/yy format.
- Teams: 32 unique values in the raw Team column (30 current franchises plus the old name "Bobcats" and one stray "Bullets" row). After standardisation, `Team Clean` has 30 (see below).
- Missing values: Date has no blanks. Team had 2 blanks (see Decisions).

### Stage 2: Separating injuries from returns
- Added a Row Type column in `clean_data` (`raw_data` left untouched), based on whether Acquired and Relinquished are filled:
  - Injury: 17,559 rows (Relinquished only)
  - Return: 9,541 rows (Acquired only)
  - Both: 1 row
  - Neither: 4 rows
  - Total: 27,105 (reconciles to the raw data)
- Reconciliation: Return + Both = 9,542 (matches the Acquired count); Injury + Both = 17,560 (matches the Relinquished count); Neither − Both = 3, which accounts for the gap in Stage 1.
- The Injury rows were copied as values into a new sheet, `stage_2` (17,559 rows; a PivotTable on `stage_2` also totals 17,559). [FILL IN: whether you kept the original row number as a column for traceability]

### Stage 3a: Season assignment
- Added two columns to `stage_2`: `Season Start Year` (number) and `Season` (text, e.g. `2014-15`). The settings sit on the `parameters` sheet as named cells: `SeasonStartMonth` (7), `ExcStart` (1 Jul 2020) and `ExcEnd` (6 Oct 2020), so the rule can be changed and tested without editing formulas.

**Rule:** A season runs from 1 July to 30 June and is labelled by its two calendar years (e.g. `2014-15` = 1 Jul 2014 to 30 Jun 2015). Offseason rows (Jul–Sep) are counted towards the **upcoming** season.

**Why:** The NBA season runs roughly October to June, so Jul–Sep rows fall outside any season. I treat an offseason report (e.g. a summer injury or surgery) as relevant to the roster going into the next season. This affects very few rows: only 91 rows in 2011–2019 (about 0.6% of those years' rows) fall in Jul–Sep, and no calendar year has more than 18.

**Sensitivity check:** I re-ran the season counts with the cutoff moved to 1 October (Jul–Sep counted towards the *previous* season). No season changed by more than 17 rows (2011-12: +17, about 0.9%; 2017-18: −13, about 0.7%), and the ranking of seasons did not change, so the choice does not affect the conclusions.

| Season | Cutoff 1 Jul (used) | Cutoff 1 Oct | Difference |
|---|---|---|---|
| 2010-11 | 1,774 | 1,775 | +1 |
| 2011-12 | 1,924 | 1,941 | +17 |
| 2012-13 | 1,868 | 1,861 | −7 |
| 2013-14 | 2,402 | 2,404 | +2 |
| 2014-15 | 1,448 | 1,451 | +3 |
| 2015-16 | 1,635 | 1,631 | −4 |
| 2016-17 | 1,824 | 1,827 | +3 |
| 2017-18 | 1,889 | 1,876 | −13 |
| 2018-19 | 1,437 | 1,438 | +1 |
| 2019-20 | 1,358 | 1,355 | −3 |
| **Total** | **17,559** | **17,559** | **0** |

**Exception (COVID, 2019-20):** The 2019-20 season was suspended in March 2020 and finished in the bubble, with the Finals ending in October 2020. All 190 rows dated 1 Jul 2020 to 6 Oct 2020 (the end of the data) are therefore assigned to `2019-20`, not the next season. No data exists for the 2020-21 season (it began in December 2020).

**Season coverage:**
- 2010-11 starts 3 Oct 2010, the first row of the data, so it is complete from its start.
- 2019-20 is a truncated, irregular season (no rows in Apr 2020).
- 2011-12 is a lockout season: Oct–Nov 2011 has 1 row in total, versus 57–258 in other Octobers. The season began on 25 Dec 2011.
- 2013-14 has the most rows (2,402), well above every other season (about 1,400–1,900). [FILL IN: what you found when you investigated, e.g. a real increase or a change in how injuries were reported]
- Season counts are therefore not directly comparable between seasons. [FILL IN: how you account for this in the analysis]

### Decisions
- **Both (1 row):** John Collins, 23/03/18. Name appeared in both columns, but Notes said "returned to lineup", so it is a return. Excluded from the injury analysis. This shows the Acquired/Relinquished rule is a shortcut, and the Notes text is the real signal.
- **Neither (4 rows):** no player named in either column (one "placed on IL", two "activated from IL", one COVID-19 entry). Excluded because they can't be attributed to a player or an injury type.
- **Total excluded at this step:** 5 of 27,105 rows (about 0.02%), so the effect on results is negligible.
- **Blank Team (2 injury rows):** rows 13009 (2/09/15, Glen Davis) and 13011 (3/09/15, Landry Fields). Filled from ESPN team history as of those dates (Glen Davis → Clippers, Landry Fields → Raptors). Edited in `clean_data` only; `raw_data` untouched.
- **Unexpected team name "Bullets" (1 row, 5/11/17):** The Washington Bullets became the Wizards in 1997, so this is a data-entry error. Changed to "Wizards" in `clean_data` (`raw_data` untouched). [FILL IN: your basis for choosing Wizards, e.g. the player's team on that date or the Notes]
- **Illness rows:** [FILL IN in Stage 3b: how rows describing illness (e.g. flu, COVID-19) are handled]

### Team name standardisation
- Team names changed during 2010-2020 (New Orleans Hornets → Pelicans in 2013; Charlotte Bobcats → Hornets in 2014), so the same franchise appears under different names. The Team column is kept as recorded; a new column `Team Clean` holds standardised names, using today's franchise names.
- Rule applied in `Team Clean`:
  - Bobcats → Hornets (the Charlotte franchise).
  - Hornets dated before 1 Jul 2013 → Pelicans (the New Orleans franchise). Hornets rows dated on or after that stay as Hornets (Charlotte).
  - All other teams unchanged.
- The "Hornets" label in the raw data covered two franchises: 259 rows before the cutoff (New Orleans) and 460 on or after it (Charlotte).
- Verification: `Team Clean` has 30 unique values.
  - Hornets: 829 rows = 369 (Bobcats) + 460 (Hornets on or after 1 Jul 2013). ✓
  - Pelicans: 835 rows = 576 (Pelicans) + 259 (Hornets before 1 Jul 2013). ✓

### Limitations
- A row is a report, not necessarily a new injury; one injury can appear in several rows (e.g. injury, then "placed on IL").
- The data has no games missed, minutes or severity, so changes over time could reflect changes in reporting, not changes in injuries.
- Some Injury rows describe illness (e.g. flu), not injury. [FILL IN: how this is handled, once decided in Stage 3b]
- Raw season counts are affected by the 2011 lockout and the 2020 COVID suspension (shorter or irregular seasons), so trend comparisons need care.
- Team is not used to define a unique injury event. [FILL IN: your reason; see note below]
- The cutoff date for the Hornets/Pelicans split is based on the franchise rename dates not on a field in the data, so rows near the cutoff could be misassigned.

### Stage 3b: Injury category (Body Part and Nature)
- Added two columns to `stage_2`: `Body Part` (which part of the body) and `Nature` (what kind of problem, e.g. sprain, fracture, surgery). Both are filled by formula from two lookup tables, `tblBodyPart` (sheet `lookup_bodypart`, [FILL IN] keywords) and `tblNature` (sheet `lookup_nature`, [FILL IN] keywords). Each has the columns Keyword, Category and Priority.
- **Why two columns:** body part is needed for the repeat-injury rule in Stage 4 (same player and same body part within N days) and for the "knee is most common" prediction. Nature keeps information that body part alone loses (e.g. surgery vs sprain on the same knee).

**Rule:**
- For each Notes cell, the formula tests every keyword with SEARCH. Among the matching keywords, the one with the lowest priority number wins, and its category is returned. If nothing matches, the label is `No match`.
- Body Part ties (two body parts at the same priority) go to the part mentioned first in the note (score = priority × 1000 + position in text).
- Priority belongs to the category: specific parts = 1, region-level words (foot, hand) = 2. Nature order: Surgery 1, Fracture 2, Dislocation 2.5, Concussion 3, Tear 4, Sprain 5, Contusion 6.5, Spasm 7, Inflammation 7.5, Soreness 8, Illness 10, Rest 11, Unspecified ("injury" only) 99.
- Side (left/right) and status text (DTD, DNP, out for season) are ignored.

**Category decisions:**
- Concussion is both a Nature and a Body Part category, so concussions count in the repeat-injury analysis.
- Thumb → Finger; toe and heel → Foot; Achilles kept as its own category (can be merged later by editing the Category column only).
- Hyperextension → Sprain; stress reaction left unmatched; appendectomy → Surgery (procedures map to Surgery).
- "Rest" outranks "injury", so "ankle injury / rest" has Body Part Ankle and Nature Rest.
- Rows with no body part (bare "placed on IL", rest, illness, DNP) are kept but labelled `No match` and excluded from the body-part analysis. [FILL IN: which questions illness rows are counted in]

**Whole-word matching:** `hip` matched inside "chip fracture in left ankle". The formula searches the note with a leading space, and `hip` has a leading space in the table so it only matches the whole word. Other short keywords were read against their matches with a UNIQUE/FILTER list, and `hip` was the only one that needed it. [FILL IN if that changes]

**Dictionary versions (share of 17,559 rows with No match):**

| Version | Body Part | Nature |
|---|---|---|
| v1 (first dictionary) | 48.7% | 32.8% |
| v2 | 40.0% | 31.4% |
| v3 | 35.7% | 26.5% |
| v4 | 34.9% | 26.2% |
| v5 (final) | [FILL IN] | [FILL IN] |

I stopped adding keywords when the biggest unmatched rows were the legitimate ones (bare "placed on IL", rest, illness, DNP) and the remaining gaps were phrases of about 10 rows or fewer.

**Checks:**
- Both pivots total 17,559. [FILL IN: confirmed after final refresh]
- Random spot-check of 50 rows: [FILL IN: errors out of 50]
- No match share by season: [FILL IN: stable or drifting]

**Problems found and fixed:** a header with a trailing space broke the structured references; a blank row in a lookup table would have matched every note; pasting over rows erased keywords; short keywords matched inside other words.