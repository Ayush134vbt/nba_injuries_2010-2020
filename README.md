## Project questions and predictions

### Questions
1. What types of injury are there, and which is the most common?
2. How do the 2010-11 and 2019-20 seasons compare in injury counts and types?
3. Do teams differ in their injuries by type?
4. Has the number of injuries increased over time?
5. Which players have the most injuries?

### Predictions (written before the analysis)
1) I would expect knee injuries to be the most common type
2) I would expect 2019-20 to have more injuries despite the COVID. 
3) I wouldn't expect teams to differ in their injuries by type. 
4) I would expect the number of injuries to increase over time 

No prediction was written for question 5.

## Data cleaning log

### Stage 1: Inspection
- Raw data: 27,105 data rows (27,106 including header), 5 columns: Date, Team, Acquired, Relinquished, Notes.
- Rows with a name in Acquired: 9,542. Rows with a name in Relinquished: 17,560. Their sum (27,102) is 3 short of the row count; explained in Stage 2.
- Date range: 3 Oct 2010 to 6 Oct 2020. Dates are stored as real Excel dates (27,105 rows have a date, matching the row count) and display in d/m/yy format.
- Teams: 32 unique values in the raw Team column (30 current franchises plus the old name "Bobcats" and one stray "Bullets" row). After standardisation, `Team Clean` has 30 (see below).
- Missing values: Date has no blanks. Team had 2 blanks (see Decisions).

### Stage 2: Separating injuries from returns
- Added a Row Type column in `clean_data` (`raw_data` left untouched), based on whether Acquired and Relinquished are filled:
  - Injury: 17,558 rows (Relinquished only)
  - Return: 9,541 rows (Acquired only)
  - Both: 1 row
  - Neither: 5 rows
  - Total: 27,105 (reconciles to the raw data)
- Reconciliation: Return + Both = 9,542 (matches the Acquired count). Injury + Both = 17,559, one short of the raw Relinquished count (17,560) because the 76ers row (Relinquished = "76ers", a team name) is reclassified as Neither (see Decisions); adding it back gives 17,560 ✓. Counting that reclassified row with the other Neither rows, Neither − Both − 1 = 3, which accounts for the gap in Stage 1.
- The Injury rows were copied as values into a new sheet, `stage_2` (17,558 rows; a PivotTable on `stage_2` also totals 17,558). The original row number was not kept; rows can be traced back by Date, player and Notes.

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
| **Total** | **17,558** | **17,558** | **0** |

**Exception (COVID, 2019-20):** The 2019-20 season was suspended in March 2020 and finished in the bubble, with the Finals ending in October 2020. All 190 rows dated 1 Jul 2020 to 6 Oct 2020 (the end of the data) are therefore assigned to `2019-20`, not the next season. No data exists for the 2020-21 season (it began in December 2020).

**Season coverage:**
- 2010-11 starts 3 Oct 2010, the first row of the data, so it is complete from its start.
- 2019-20 is a truncated, irregular season (no rows in Apr 2020).
- 2011-12 is a lockout season: Oct–Nov 2011 has 1 row in total, versus 57–258 in other Octobers. The season began on 25 Dec 2011.
- 2013-14 has the most rows (2,402), well above every other season (about 1,400–1,900). About 68% of its rows are "(DNP)" entries (see "Reporting changes across seasons"), so the peak reflects how the source recorded injuries, not necessarily more injuries.
- Season counts are therefore not directly comparable between seasons. This is handled in Stage 4 (unique injury events) and with the caveats described under "Reporting changes across seasons".

### Stage 3b: Injury category (Body Part and Nature)
- Added two columns to `stage_2`: `Body Part` (which part of the body) and `Nature` (what kind of problem, e.g. sprain, fracture, surgery). Both are filled by formula from two lookup tables, `tblBodyPart` (sheet `lookup_bodypart`, 29 keywords) and `tblNature` (sheet `lookup_nature`, 31 keywords). Each has the columns Keyword, Category and Priority. I also added a `Status` column (see "Reporting changes across seasons" below).
- **Why two columns:** body part is needed for the repeat-injury rule in Stage 4 (same player and same body part within N days) and for the "knee is most common" prediction. Nature keeps information that body part alone loses (e.g. surgery vs sprain on the same knee).

**Rule:**
- For each Notes cell, the formula tests every keyword with SEARCH. Among the matching keywords, the one with the lowest priority number wins, and its category is returned. If nothing matches, the label is `No match`.
- Body Part ties (two body parts at the same priority) go to the part mentioned first in the note (score = priority × 1000 + position in text).
- Priority belongs to the category: specific parts = 1, region-level words (foot, hand, leg) = 2. Nature order: Surgery 1, Fracture 2, Dislocation 2.5, Concussion 3, Tear 4, Sprain 5, Contusion 6.5, Spasm 7, Inflammation 7.5, Soreness 8, Illness 10, Rest 11, Unspecified ("injury" only) 99.
- Side (left/right) and status text (DTD, DNP, out for season) are ignored.

**Category decisions:**
- Concussion is both a Nature and a Body Part category, so concussions count in the repeat-injury analysis.
- Thumb → Finger; toe and heel → Foot; Achilles kept as its own category (can be merged later by editing the Category column only).
- Hyperextension → Sprain; stress reaction left unmatched; appendectomy → Surgery (procedures map to Surgery).
- "Rest" outranks "injury", so "ankle injury / rest" has Body Part Ankle and Nature Rest.
- Rows with no body part (bare "placed on IL", rest, illness, DNP) are kept but labelled `No match` and excluded from the body-part analysis. Illness is reported as a separate count (see Decisions).

**Whole-word matching:** short keywords can match inside other words: `hip` matched "chip fracture in left ankle", and `leg` matched "legal problems". The formula pads the note with a space at each end, and `hip` and `leg` carry spaces in the table so they only match whole words. Other keywords were read against their matches with a UNIQUE/FILTER list.

**Dictionary versions (share of 17,558 rows with No match):**

| Version | Body Part | Nature |
|---|---|---|
| v1 (first dictionary) | 48.7% | 32.8% |
| v2 | 40.0% | 31.4% |
| v3 | 35.7% | 26.5% |
| v4 | 34.9% | 26.2% |
| v5 (final) | 34.1% | 23.2% |

I stopped adding keywords when the biggest unmatched rows were the legitimate ones (bare "placed on IL", rest, illness, DNP) and the remaining gaps were phrases of about 10 rows or fewer.

**Checks:**
- Both pivots total 17,558, with no blank or zero category. Confirmed after refresh.
- **Spot-check:** 50 random rows (sample fixed as values), judged blind against these rules. Body Part: 49 of 50 correct (the miss: "bruised left leg", where `leg` was not yet a keyword). Nature: 49 of 50 (the miss: "adverse reaction to medicine", not matched as illness). Both were fixed afterwards (keywords `leg`, `allergic`, `adverse`). 35 of the 50 rows had a body part and 15 were No match. One error in 50 gives a 95% interval of roughly 0.4% to 10% for the error rate, so the sample is too small to be precise. It was not repeated on a sample of rows with a body part only.
- One more ambiguous row was counted as correct: a note naming two problems ("sore foot / ankle injury") gets one Body Part and one Nature, chosen independently.

**Problems found and fixed:** a header with a trailing space broke the structured references; a blank row in a lookup table would have matched every note; pasting over rows erased keywords; short keywords matched inside other words.

### Reporting changes across seasons
- **No match share by season (Body Part):** 2010-11 37.9%, 2011-12 27.6%, 2012-13 27.2%, 2013-14 25.2%, 2014-15 41.6%, 2015-16 43.3%, 2016-17 43.2%, 2017-18 43.9%, 2018-19 29.7%, 2019-20 23.8%. It is not flat. The spot-check found about 1 error in 50, so the dictionary does not explain the shift.
- I added a `Status` column from the format of each note: IL (contains "placed on IL"), DNP, DTD, Out ("(out for season/indefinitely)") or Other. Counts total 17,558 (DNP 4,654; DTD 3,387; IL 8,302; Out 1,156; Other 59).

| Season | Rows | DNP | DTD | IL | Body Part No match |
|---|---|---|---|---|---|
| 2010-11 | 1,774 | 37.7% | 3.7% | 53.6% | 37.9% |
| 2011-12 | 1,924 | 63.2% | 2.7% | 30.2% | 27.6% |
| 2012-13 | 1,868 | 58.1% | 2.4% | 34.1% | 27.2% |
| 2013-14 | 2,402 | 68.4% | 1.2% | 25.7% | 25.2% |
| 2014-15 | 1,448 | 1.4% | 34.3% | 53.5% | 41.6% |
| 2015-16 | 1,635 | 0.4% | 40.6% | 49.9% | 43.3% |
| 2016-17 | 1,824 | 0.6% | 37.7% | 53.3% | 43.2% |
| 2017-18 | 1,889 | 0.2% | 26.4% | 65.3% | 43.9% |
| 2018-19 | 1,436 | 0.0% | 31.3% | 60.7% | 29.7% |
| 2019-20 | 1,358 | 0.0% | 29.3% | 62.7% | 23.8% |

- **The 2013-14 explanation:** "(DNP)" entries make up 68% of that season's rows (1,643 of 2,402) and almost vanish from 2014-15 on, with "(DTD)" entries growing at the same time. The likely explanation is a change in how the source recorded injuries around 2014-15: earlier seasons contain many per-game "did not play" entries, so the same injury appears in several rows.
- **Check on one player:** Jason Smith (Pelicans, 2013-14) has 38 DNP rows, all for the right knee ("bone bruise in right knee" on 27 Dec 2013, then "right knee injury (DNP)" from 18 Jan 2014). After 18 Jan the rows fall every 1–3 days, with gaps of up to 10 days (12–22 Feb). This is consistent with one row per missed game, so a single injury appears as many rows. The Nature label changes within the run (Contusion, then Unspecified) but the Body Part stays Knee, which is why Stage 4 matches on Body Part and not Nature.
- **Consequence:** raw row counts cannot be compared across the 2014 break, and a drop in rows in 2014-15 is not evidence of fewer injuries. DNP notes almost always name a body part, while bare "placed on IL" notes do not, which is why the No match share moves with the format mix.
- **How seasons are made comparable:** Stage 4 collapses repeated reports into unique injury events (same player and same Body Part within 60 days), so counts no longer depend on how many rows the source wrote per injury. Events are still compared with care across the 2014-15 and 2018-19 recording changes; see Stage 4 for the results and the range for rows with no body part.

### Decisions
- **Both (1 row):** John Collins, 23/03/18. Name appeared in both columns, but Notes said "returned to lineup", so it is a return. Excluded from the injury analysis. This shows the Acquired/Relinquished rule is a shortcut, and the Notes text is the real signal.
- **Neither (4 rows):** no player named in either column (one "placed on IL", two "activated from IL", one COVID-19 entry). Excluded because they can't be attributed to a player or an injury type.
- **Blank Team (2 injury rows):** rows 13009 (2/09/15, Glen Davis) and 13011 (3/09/15, Landry Fields). Filled from ESPN team history as of those dates (Glen Davis → Clippers, Landry Fields → Raptors). Edited in `clean_data` only; `raw_data` untouched.
- **Unexpected team name "Bullets" (1 row, 5/11/17):** The Washington Bullets became the Wizards in 1997, so this is a data-entry error. Changed to "Wizards" in `clean_data` (`raw_data` untouched). Basis: the player on that row (Marion Hillard) was on the Wizards on that date, confirmed via ESPN's player history page.
- **Unexpected player name "76ers" (1 injury row, 27/12/18):** Raw row 23271 has Relinquished = "76ers" (a team name) with Notes "placed on IL". This is a data-entry error. Unlike the Bullets row, no player can be identified from the note, so the row is treated as Neither (unknown player) in `clean_data` (Row Type changed from Injury to Neither; `raw_data` untouched) and excluded from the injury analysis.
- **Illness rows (e.g. flu, stomach virus, infections):** kept, not deleted. They get Nature = Illness and, because they name no body part, Body Part = No match, so they fall outside the body-part analysis. Illness is reported as a separate count.
- **Total excluded at this step:** 6 of 27,105 rows (about 0.02%), so the effect on results is negligible.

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
- The recording style of the notes changed around 2014-15 (see "Reporting changes across seasons"), so counts of rows are not comparable across seasons without de-duplication.
- Raw season counts are also affected by the 2011 lockout and the 2020 COVID suspension (shorter or irregular seasons), so trend comparisons need care.
- Some rows describe illness (e.g. flu), not injury. They are kept and labelled Nature = Illness (see Decisions).
- About 34% of rows have no body part (many are bare "placed on IL") and are excluded from the body-part analysis; Nature could not be classified for about 23% of rows.
- Each note gets one Body Part and one Nature, chosen independently, so a note naming two injuries can receive a mismatched pair (e.g. "fractured tibia in left leg and dislocated left ankle" is labelled Ankle / Fracture).
- Left and right side are ignored, so a left-ankle and a right-ankle sprain count as the same body part (this affects repeat-injury counts in Stage 4).
- Labels were checked on a random sample of 50 rows, not every row (about 1 error in 50, with a wide interval).
- Team is not used to define a unique injury event: an injury belongs to a player, not a team, and players get traded mid-injury, so including Team would split one injury into two events.
- The cutoff date for the Hornets/Pelicans split is based on the franchise rename dates not on a field in the data, so rows near the cutoff could be misassigned.

## Stage 4: Unique injury events

### Definition
A unique injury event is a run of injury rows for the **same player and the same Body Part (ignoring side)** in which each row falls within **N days of the previous row**. The window is chained from the previous row, not from the first row, so a long run of per-game DNP rows (e.g. Jason Smith's 2013-14 knee injury) stays one event. The event is dated from its first row. **N = 60 days** (see "Choosing N").

### Method
- **Matched set:** the 11,506 injury rows that have a Body Part, excluding Rest and Illness, copied as values to `stage_4_events` and sorted by player, Body Part and date. `Gap days` is the days since the previous row for the same player and Body Part. `Event Start` is 1 if there is no previous row or the gap is more than N, and 0 otherwise. N is a named cell (`NWindow`), so it can be changed and re-tested. Events per season = sum of `Event Start` by Season.
- **Unmatched set:** the 4,353 rows with Body Part = No match, excluding Rest and Illness, in `stage_4_unmatched`, sorted by player and date.
- **Reconciliation:** 11,506 matched + 4,353 unmatched + 1,699 Rest/Illness = 17,558 injury rows.

### Rules
- **Team is not part of the key.** An injury belongs to the player and players are traded mid-injury. Of the 5,858 continuation rows at N = 60 (same player and Body Part, gap of 60 days or less), only 32 (0.55%) changed team, so adding Team to the key would add at most 32 events (0.6%). Each event is assigned to the team on its first row.
- **Rows with no Body Part** (e.g. plain "placed on IL") cannot be matched on Body Part, so their number of events is reported as a range: every row its own event (upper bound), or rows by the same player within N days merged (lower bound).
- **Rest rows are not injuries** and are excluded from injury counts.
- **Illness rows** (Nature = Illness) are reported as a separate count.

### Findings on how the source recorded injuries
Raw row counts are not comparable across seasons. The source changed its recording style:

| Seasons | Change |
|---|---|
| 2010-11 to 2013-14 | Many per-game "(DNP)" rows; one injury appears as many rows |
| 2014-15 to 2017-18 | "(DTD)" and IL entries begin; Rest rows are 5-9% of rows (0.6-3.3% before) |
| 2018-19 to 2019-20 | Rest rows absent (0.00%); Nature often missing (22-24% Unspecified vs 5-14% earlier), but Body Part is still recorded |

Body Part is therefore the main "type" dimension; Nature is reported with its Unspecified share. Illness is 4-7% of rows in most seasons and 10.1% in 2019-20 (137 rows, of which only 9 mention COVID-19).

### No match sample (n = 35 per group)
Body Part = No match rows were sampled for two periods and labelled by reason:

| Group | IL no reason | Rest | Illness | Missed keyword |
|---|---|---|---|---|
| 2010-11 | 28 | 2 | 4 | 1 |
| 2014-15 to 2017-18 | 19 | 6 | 8 | 2 |

Later seasons were checked on the full data (Nature pivot, top note texts) rather than by further sampling. With n = 35 each percentage is about +/-13 points, so only large differences are meaningful.

### Choosing N
Gaps (in days) between consecutive rows for the same player and Body Part, 7,952 in total:

| Gap (days) | Count | Share of gaps | Share per day |
|---|---|---|---|
| 0-3 | 3,947 | 49.6% | 12.4% |
| 4-7 | 700 | 8.8% | 2.2% |
| 8-14 | 413 | 5.2% | 0.74% |
| 15-30 | 442 | 5.6% | 0.35% |
| 31-60 | 356 | 4.5% | 0.15% |
| 61-90 | 199 | 2.5% | 0.083% |
| 91-180 | 226 | 2.8% | 0.032% |
| 181-365 | 583 | 7.3% | 0.040% |
| 366+ | 1,086 | 13.7% | |

Because the buckets have different widths, the per-day share is the fair comparison. It falls steeply and reaches a floor of roughly 0.03-0.04% per day from 91 days onward. I read that floor as the background rate of unrelated injuries to the same body part. On that basis about three-quarters of 31-60 day gaps are the same injury continuing, but only about half of 61-90 day gaps, so **N = 60** is the cut-off. Sensitivity: N = 30 gives 6,004 events, N = 60 gives 5,648 and N = 90 gives 5,449 (about 9% spread across the range).

### Results
Events per season. Matched events use rows with a Body Part (Rest and Illness excluded). The unmatched events are bounded because they cannot be matched on Body Part.

| Season | Matched | Unmatched (lower) | Unmatched (upper) | Total (lower) | Total (upper) |
|---|---|---|---|---|---|
| 2010-11 | 496 | 230 | 558 | 726 | 1,054 |
| 2011-12 | 430 | 186 | 395 | 616 | 825 |
| 2012-13 | 529 | 181 | 392 | 710 | 921 |
| 2013-14 | 491 | 172 | 427 | 663 | 918 |
| 2014-15 | 586 | 206 | 432 | 792 | 1,018 |
| 2015-16 | 559 | 208 | 474 | 767 | 1,033 |
| 2016-17 | 590 | 209 | 529 | 799 | 1,119 |
| 2017-18 | 643 | 268 | 637 | 911 | 1,280 |
| 2018-19 | 640 | 144 | 323 | 784 | 963 |
| 2019-20 | 684 | 119 | 186 | 803 | 870 |
| **Total** | **5,648** | **1,923** | **4,353** | **7,571** | **10,001** |

- **Unmatched upper bound:** every row is its own event (4,353 rows).
- **Unmatched lower bound:** rows by the same player within 60 days are merged (1,923).
- The direction of change from 2010-11 to 2019-20 depends on the bound used (about +11% on the lower total, -17% on the upper), so comparisons across recording eras are treated with caution. Season counts are not yet adjusted for season length (2011 lockout, 2019-20).
- Of the 2,430 short-gap rows in the unmatched set, 2,076 (85.4%) repeat the previous row's exact note, mostly plain "placed on IL", and 354 (14.6%) differ. Identical wording cannot show whether a pair is the same injury re-listed or a new stint, so the true number of unmatched events remains somewhere in the 1,923-4,353 range. Many differing pairs are the same injury described differently (e.g. "hernia (DNP)" then "surgery to repair sports hernia"), because those body parts are missing from the keyword table.

### Known limitations (Stage 4)
- **Unmatched events are a range**, not a single number (see Results).
- **Missed Body Part keywords:** "adductor" (72 rows), "rib" (77) and "nose" (35) are not in `tblBodyPart`. These 184 rows (1.0% of 17,558) stay as No match.
- **Side ignored:** left and right of the same body part are treated as one injury, so a left-then-right injury in one window would be merged.
- **Non-injury rows beyond Rest:** a few notes ("personal reasons", "conditioning") are not injuries but are not labelled Rest.
- **Nature not comparable** with 2018-20, where it is often missing.
- **The choice of N** moves the matched total by about 9% across 30-90 days.

## Stage 5: PivotTables and charts

**Source for all pivots:** `tblEvents` (sheet `events_values`), a values copy of
`stage_4_events`. One event = same player and Body Part with each row within 60
days of the previous. Pivots sum **Event Start** (1 on the first row of an event,
0 on continuation rows), so totals count events, not rows. All totals reconcile to
5,648 matched events. A "(blank)" row with 0 events was filtered out of the
Body Part pivots.

### Prediction status

| # | Prediction (written before analysis) | Status |
|---|---|---|
| 1 | Knee injuries are the most common | Not supported: ankle was marginally higher (1,128 vs 1,115). Near-tie. |
| 2 | 2019-20 has more injuries than 2010-11, despite COVID | Supported on matched events only; not established overall (see Q2). |
| 3 | Teams do not differ in injuries by type | Not supported at 5% (p = 0.013), but the effect is small (V = 0.10) and diffuse (see Q3). |
| 4 | The number of injuries increases over time | Can't tell: direction depends on the unmatched bound; rise within 2014-18 only (see Q4). |
| 5 | (none written) | No prediction was written before the analysis, so there is no prediction check for Q5. |

### Q1: Types of injury and the most common

**Method:** PivotTable on `tblEvents` (sheet `events_values`), Body Part in rows,
Sum of Event Start as the value (one event = same player and Body Part, each row
within 60 days of the previous). An empty "(blank)" row (0 events) was filtered
out. Pivot grand total reconciles to 5,648 matched events.

**Result (matched events only, n = 5,648; 22 body parts):**

| Rank | Body Part | Events | Share of matched |
|------|-----------|--------|------------------|
| 1 | Ankle | 1,128 | 19.97% |
| 2 | Knee | 1,115 | 19.74% |
| 3 | Back | 520 | 9.21% |
| 4 | Foot | 484 | 8.57% |

Ankle and knee together make up 39.71% of matched events; the top four make up 57.49%.

Chart: `figures/q1_body_part.png` (top 10 of 22 body parts, the remaining 12 grouped
as "Other" (1,040 events)).

**Limitation:** a further 1,923 to 4,353 events have no Body Part and are not
counted here.

**Finding:** Ankle, knee, back and foot were the most common body parts, together making up 57.49% of matched events. These figures cover matched events only. A further 1,923 to 4,353 events have no Body Part recorded, so the results could differ if those events had been classified. Ankle and knee are each more than twice as common as the third-ranked body part (back, 520 events), so they are likely to remain the top two unless the unmatched events are distributed very differently from the matched ones. That cannot be checked, because those events have no Body Part.

**Prediction check:** Not supported. I predicted knee injuries would be the most
common, but ankle injuries were slightly higher (1,128 vs 1,115, a gap of 13
events). A gap this small could shrink, grow or reverse if the unmatched events
were classified, so ankle and knee are best described as a near-tie for first.

### Q2: 2010-11 vs 2019-20

**Method:** PivotTable with Body Part in rows, Season in columns, Sum of Event
Start as the value, shown as counts and as % of column total. Column totals
reconcile to Stage 4 (496 and 684 matched events).

**Counts:** matched events rose from 496 (2010-11) to 684 (2019-20), +38%. This
counts only events with a Body Part. Including the unmatched events gives about
+11% at the lower bound and about -17% at the upper bound, so the direction of
change depends on how the unmatched events are counted. The matched share of all
events rose between the two seasons: from 68.3% to 85.2% at the lower bound and
from 47.1% to 78.6% at the upper bound. A larger share of events had a Body Part
recorded in 2019-20, so part of the rise in matched events may reflect better
recording rather than more injuries. Neither season is adjusted for season
length, and 2019-20 was irregular.

**Types (share of each season's matched events):** knee fell from 24.40% to 19.44%
(-4.96 points), back from 10.28% to 7.16% (-3.12), ankle from 20.56% to 18.13%
(-2.43) and foot from 8.87% to 6.58% (-2.29). The largest rises were shoulder
(+2.15 points), hip (+1.93) and hamstring (+1.82). Several categories have small
counts (for example shoulder 14 vs 34, concussion 9 vs 21), so a few events move
the percentages noticeably. Knee exceeds ankle in both seasons (121 vs 102 and
133 vs 124), although ankle leads over the full decade, which is consistent with
the near-tie found in Q1.

**Prediction check:** "2019-20 has more injuries than 2010-11 despite COVID" is
supported on matched events only and not established overall, because the
direction flips with the unmatched bound.

**Limitations:** the two seasons come from different recording eras (2010-11 mostly
per-game DNP rows; 2019-20 IL entries with no Rest rows), 1,923 to 4,353 events have
no Body Part, and no statistical test was run on the differences in type shares.

### Q3: Do teams differ in injury type?

**Method:** I compared the 30 teams on the top 5 body parts from Q1 (ankle, knee,
back, foot, hamstring; n = 3,528 matched events). The five were chosen from the
pooled data before looking at team results; the 5th place is a near-tie
(hamstring 281 vs shoulder 274), so the cutoff is arbitrary. Each event is
assigned to the team on its first row. Test: chi-square test of independence on
the 30 x 5 table of counts, with expected counts = row total x column total /
grand total (smallest expected count 7.17, above the usual minimum of 5).
Adjusted standardised residuals show where any difference sits: the Pearson
residual, (observed - expected) / sqrt(expected), divided by
sqrt((1 - row total / n) x (1 - column total / n)).

**Decision rule:** no rule was written down before running the test. I used the
conventional 5% significance level and read Cramer's V alongside the p-value,
because with 3,528 events even very small differences can be statistically
detectable.

**Result:** chi-square = 152.75, df = 116, p = 0.013, Cramer's V = 0.10 (a small
effect). 10 of 150 adjusted standardised residuals are beyond +/-2, compared with
about 7 expected by chance. The largest is -2.89 (76ers, ankle: fewer events than
expected), followed by -2.84 (Hawks, foot: also fewer). None passes the Bonferroni
cutoff of about +/-3.59 for testing 150 cells at once. The cells are not
independent, so the comparison with 7 is only a rough guide.

**Finding:** the overall test detects a difference in the mix of top-5 injury types
between teams. Many small departures add up to a significant overall result, but no
single one is large enough to survive correction for 150 comparisons, so I cannot
single out any team and body-part combination as clearly different.

**Prediction check:** "teams will not differ in injuries by type" is not supported
by the overall test at the 5% level (p = 0.013), but the effect is small (V = 0.10)
and diffuse, so teams look broadly similar in practice.

**Limitations:** events from the same player are not independent, so the p-value is
probably somewhat too small; differences between teams may reflect how each team's
injuries were reported in the source and not real differences in injury type; only
the top 5 types are included, so the other 17 body parts and the 1,923 to 4,353
unmatched events are not tested.

Figure: `figures/q3_team_residuals.png` (adjusted standardised residuals)

### Q4: Has the number of injuries increased over time?

**Method:** unique injury events per season, shown three ways: matched events,
matched + unmatched lower bound, and matched + unmatched upper bound. Changes are
compared within recording eras (last season / first season - 1). The Q4 table
(sheet `q4_trend`) was copied from the Stage 4 results.

**Decision rule (set after seeing the season counts):** "increased" only if all
three measures rise and the result does not depend on a recording change.

| Era | Matched | Total lower | Total upper |
|---|---|---|---|
| 2010-14 | -1.0% | -8.7% | -12.9% |
| 2014-18 | +9.7% | +15.0% | +25.7% |
| 2018-20 | +6.9% | +2.4% | -9.7% |

**Result:** from 2010-11 to 2019-20, matched events rose 38% and the lower total
about 11%, but the upper total fell about 17%. In 2010-14 the counts moved up and
down and ended lower. In 2014-18 all three measures ended higher, mostly because
of 2017-18; matched and lower totals dipped in 2015-16. In 2018-20 the measures
disagree.

**Prediction check:** whether injuries increased over the decade cannot be
determined. There is a rise within 2014-18, but the direction over the whole
period depends on how unmatched events are counted, and the recording style
changed between eras.

**Limitations:** counts are not adjusted for season length (2011-12 lockout,
irregular 2019-20), each era has only two to four seasons, and no statistical
test was run.

### Q5: Which players have the most injuries?

**Method:** PivotTable on `tblEvents` (sheet `events_values`), Player in rows, Sum
of Event Start as the value, sorted largest to smallest. With no filter the grand
total reconciles to 5,648 matched events. An event belongs to the player, so
Team is not used. I then kept players with 25 or more events (Value Filter,
greater than or equal to 25), copied the result to plain cells and charted
that copy, so later pivot changes cannot alter the chart.

**Decision rule (set after seeing the ranked list):** a strict top 10 would have
cut through a three-way tie at 25 events (rank 10) and dropped two of the three
players arbitrarily, so I used a cutoff of 25 or more. This gives 12 players.

**Result (matched events only; Rest and Illness excluded):**

| Rank | Player | Events |
|------|--------|--------|
| 1 | Anthony Davis | 35 |
| 2 | Dwyane Wade | 33 |
| =3 | Nene Hilario, Kyrie Irving, Kevin Love, Derrick Rose | 30 each |
| 7 | Rajon Rondo | 29 |
| 8 | Danilo Gallinari | 28 |
| 9 | Jameer Nelson | 26 |
| =10 | Wilson Chandler, Tony Parker, Ersan Ilyasova | 25 each |

The 12 players account for 346 of 5,648 matched events (6.1%). Davis, the highest,
has 35 events (0.6% of all matched events). The gap from first place to the cutoff is
10 events, and the gaps between neighbouring ranks are 0 to 3 events, so the exact
order is fragile and the ties matter.

Chart: `figures/q5_top_players.png`

**Finding:** no single player stands far above the rest. Davis (35) leads Wade (33)
by 2 events and the four players tied at 30 by 5; Wade leads that group by 3. The
top of the list is better described as a cluster than a clear ranking.

**Prediction check:** no prediction was written for Q5 before the analysis, so
there is none to check.

**Limitations:**
- Counts cover matched events only. A player with many "placed on IL" rows and no
  Body Part is undercounted, because those 1,923 to 4,353 events are not counted
  for any player here.
- Counts are raw. The data has no games played, minutes or seasons per player, so
  a player who appears in more seasons has more opportunity to be injured. This
  ranks players by recorded events, not by injury proneness.
- An event is the same player and Body Part within 60 days of the previous row.
  Repeated injuries to the same body part within that window count once, and
  recurrences after a longer gap count again.
- 352 Player values had leading or trailing spaces. I tested whether the same
  player appeared under both a spaced and an unspaced name (0 cases), so no
  counts are split. Other spelling variants were not checked systematically.
- The 25-event cutoff was chosen after seeing the list, and no statistical test
  was run on the differences between players.

## Figures
- `figures/q1_body_part.png`: top 10 body parts plus "Other", matched events (counts)
- `figures/q2_shares_by_season.png`: body-part share of matched events, 2010-11 vs 2019-20
- `figures/q3_team_residuals.png`: adjusted standardised residuals, team by body part
- `figures/q4_trend.png`: injury events per season (matched, total lower, total upper) with era markers
- `figures/q5_top_players.png`: players with 25+ matched injury events

## Summary of findings

A ten-season dataset of NBA transaction notes (27,105 rows, 2010-11 to 2019-20) was reduced to 5,648 unique matched injury events, with a further 1,923 to 4,353 unmatched events whose body part was not recorded. The dataset describes reports, not injuries — the recording style changed twice (around 2014-15 and 2018-19), so raw row counts are not comparable between seasons.

- **Most common body parts (Q1):** ankle (1,128) and knee (1,115) are a near-tie for first, together about 40% of matched events; back (520) and foot (484) round out the top four.
- **2010-11 vs 2019-20 (Q2):** matched events rose 38% (496 → 684), but the direction flips to -17% at the unmatched upper bound. Part of the rise reflects better body-part recording in 2019-20, so the comparison is not settled.
- **Teams differ in injury type (Q3):** chi-square on 30 teams × top-5 body parts gives p = 0.013, but Cramér's V = 0.10 is a small effect and no single team-by-body-part cell survives Bonferroni correction. Teams look broadly similar in practice.
- **Change over time (Q4):** cannot be determined. Matched events rose and the lower total rose modestly over the decade, but the upper total fell; and the recording style changed between eras. Only within 2014-18 do all three measures rise together.
- **Top players (Q5):** 12 players had 25+ matched events, led by Anthony Davis (35) and Dwyane Wade (33), with four players tied at 30. The top of the list is a cluster rather than a clear ranking, and counts are not adjusted for how many seasons or minutes each player had.

Three predictions were written before the analysis. One (teams do not differ) was not supported by the overall test but fits practically; two (knee most common; more injuries in 2019-20) are unsupported or undecidable once the limitations are honoured; one (injuries rise over time) is undecidable from this data.