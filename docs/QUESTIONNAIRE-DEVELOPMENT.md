# Questionnaire development — short summary

The questionnaire was built as the **subjective measurement instrument** of
the climate-chamber experiment. It was developed alongside the study rather
than borrowed unchanged, and it is the source of the paper's central
"lower-extremity" and "preferred temperature" findings.

## What was measured

The instrument has three blocks, all answered once per condition (four
conditions per participant):

1. **Thermal sensation and comfort**, rated for **16 body regions** —
   head, chest, back, hips, left/right upper arm, left/right forearm,
   left/right hand, left/right upper leg, left/right lower leg, left/right
   foot — plus an overall ("Gesamt") rating.
2. **Expected / wished / preferred temperatures** — preferred temperature
   while sitting, while walking 60 min, while walking 15 min (four bouts),
   plus per-day questions asking whether the participant wanted the room
   warmer or cooler and by how many degrees.
3. **Personal factors** — self-description (sensitive to heat / cold / both /
   neither), general thermal preference, factors outside room temperature
   (fatigue, hunger, stress, lighting), a 0–10 influence rating for each test
   day, and open-ended feedback.

A separate **sweating score** was recorded per condition and used as an
additional physiological-comfort indicator.

## How it was analysed (from the notebooks)

- Digitised responses were loaded from the `Questioannaire` sheet with
  `pandas`, coerced to numeric, and the 16 comfort items were compared
  across the four conditions.
- **Normality** was checked with Shapiro–Wilk per column; where the
  assumption held, paired *t*-tests were used, otherwise **Wilcoxon**
  signed-rank. Effect sizes were reported as Cohen's *d* (or matched-rank
  *r*), with **Bonferroni** correction for multiple comparisons.
- Preferred-temperature responses were converted to a heatmap across
  participants (rows = question, columns = participant, plus a mean column).
- Categorical items (personal sensitivity, preference, reported factors)
  were counted and cross-tabulated; open answers were grouped by theme.

## What the questionnaire produced

- **Sensation rose while walking; comfort did not fall.** The region-by-region
  significance plot shows comfort changes concentrated in the lower body —
  the foot/leg panels carry the largest condition effects.
- **Walking lowered desired temperature.** Mean preferred temperature:
  **22.6 °C sitting**, **19.2 °C for 60 min walking**, **19.8 °C for the
  15-min bouts** — about 2–3 °C lower while moving.
- **Sweating scores** separated the conditions strongly at 23 °C (sitting vs.
  walking, paired *t* ≈ −7.2 to −11.5, Bonferroni-corrected *p* < .001,
  Cohen's *d* up to −3.3), but not between 19 °C walking formats.
- **Factors named by participants**: fatigue and hunger read as cooling,
  stress as warming; clothing and caffeine were recurring free-text themes.
- Open feedback flagged study-relevant issues (e.g. "19 °C when sitting is a
  little too cold", "I perform better when it is cooler", and a note that the
  scale felt standardised) — useful for revising the instrument in a follow-up.

## Files

- `notebooks/questionnaire/Q_.ipynb` — preparation, normality tests, paired
  comparisons, preferred-temperature heatmap, factor tables.
- `notebooks/questionnaire/Q_Findings.ipynb` — written interpretation of each
  questionnaire block, including the open-answer theme table.
- `docs/figures/elb/Q_*.png` — exported questionnaire figures.
- `data/processed/Digitalisierung_Laufband_Daten.xlsx` — digitised responses
  (sheet `Questioannaire`, subject codes only).
