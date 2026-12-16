# Experiment design and statistical analysis of a thermal-comfort study

**Lowering indoor temperature through treadmill walking: thermal sensation,
thermal comfort and performance in a climate chamber.**

A climate-chamber experiment testing whether walking at a desk can offset a
lower room temperature without reducing comfort — and what that means for
heating energy demand in offices.

## Study at a glance

| | |
|---|---|
| Participants | 12 healthy adults |
| Design | controlled, repeated measures, 4 conditions |
| Temperature | 19 °C and 23 °C |
| Activity | sitting vs. walking on a treadmill |
| Outcomes | subjective thermal sensation and comfort (16 body regions), environmental temperature and relative humidity, treadmill performance |
| Analysis | descriptive statistics, condition comparisons, Spearman correlations, preference analysis |

### The four conditions

The design crosses two set temperatures (19 °C, 23 °C) with two activity
modes (sitting, treadmill walking), giving a 2×2 within-subject structure.
Subjective ratings were collected with a region-by-region questionnaire;
environmental parameters and performance metrics were recorded alongside.

## What the analysis found

- **Walking increased thermal sensation**, especially in the lower
  extremities — the body's own metabolic heat is felt most where the muscles
  work.
- **Overall thermal comfort remained largely unaffected** across conditions:
  higher sensation did *not* translate into lower comfort.
- **Correlations shifted sign** with condition: positive monotonicity in the
  cold-sitting condition became negative monotonicity in the warm-walking
  condition — consistent with metabolic heat in warmth reducing comfort
  even as sensation rises.
- **Participants preferred lower temperatures while walking**, roughly
  2–3 °C below their sitting preference.
- **Performance** depended on the duration format (continuous 60 min vs.
  four 15-min bouts) for mean pace; environmental temperature did not
  significantly change distance or velocity.

The practical implication: movement-generated metabolic heat can be used to
lower indoor set-points without a comfort penalty — a combined health- and
energy-oriented workplace design.

## Repository layout

```
docs/
  Project_Elbenglück_Analysis_Outcome.docx   final analysis report
  Elbenglück_Draft_v1.3.docx                 final study draft
  figures/elb/                                performance + questionnaire figures
  figures/rkl/                                skin-temperature + thermal-comfort figures
notebooks/
  thermal-comfort/   treadmill performance, questionnaire and findings notebooks
  skin-temperature/  skin-temperature, subjective-evaluation and combined-analysis notebooks
  questionnaire/     Q_ / Q_Findings — questionnaire development and evaluation
data/processed/      de-identified aggregate tables (subject codes only)
DATA-PRIVACY.md      what was excluded and why
```

### 1. Experiment design and statistical analysis

The `thermal-comfort/` notebooks cover the performance metrics — average
pace, maximum pace, distance and velocity — their day-wise distributions and
their correlations, plus the subjective temperature-preference results.
`skin-temperature/` holds the physiological and subjective-evaluation
analysis (skin temperature by body region, comfort/sensation ratings,
mean comparisons and heatmaps). Both layers are brought together in the
combined-analysis notebooks.

### 2. Questionnaire development

The `questionnaire/` notebooks document the construction and evaluation of
the region-by-region thermal questionnaire: which temperatures people
expect and prefer, how categorical responses distribute, and how the
comfort and sensation items behave across the four conditions. The
questionnaire is a **methodological contribution of this project**, not a
generic instrument: its 16 body regions and the way they are scored are part
of what produced the lower-extremity finding.

The scanned, filled questionnaires themselves are **not** included — see
`DATA-PRIVACY.md`.

### 3. Reports

Two Word documents in `docs/` carry the full write-up: the final analysis
outcome and the study draft (abstract, methods, results, discussion). They
are the narrative counterpart to the reproducible notebooks.

## Reproducing the analysis

The notebooks were developed in Jupyter with a standard scientific Python
stack (NumPy, pandas, SciPy, matplotlib, seaborn). Data files are in
`data/processed/`. Notebook outputs and embedded image attachments were
stripped so the code and the exported figures are versioned separately;
re-run a notebook to regenerate its numbers, and use `docs/figures/` for
the published plots.

## Privacy

Participant-level and identifying materials are deliberately excluded from
this public repository. See [`DATA-PRIVACY.md`](DATA-PRIVACY.md).
