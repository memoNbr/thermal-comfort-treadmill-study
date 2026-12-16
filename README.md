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

## What was actually measured

| Layer | Instrument | Resolution | Example variables |
|---|---|---|---|
| Subjective | 16-region thermal sensation & comfort questionnaire, sweating score, temperature preferences | once per condition | `19_sitz`, `19_60_geh`, `19_15_geh`, `23_sitz`, `23_60_geh`, `23_15_geh`, `bvrzgn_sitz_t`, `wnsch_tag01_t` … |
| Environmental | chamber temperature and relative humidity, left and right | continuous / per condition | RTL temperature and RH series |
| Physiological | skin temperature at body regions | high-frequency log | per-subject sensor series (excluded from this public repo) |
| Performance | treadmill output | per minute / per bout | average pace, maximum pace, velocity, distance; 60-min continuous vs. 4×15 min |

The 2×2 structure is visible in the condition codes: `19_sitz` (cold sitting),
`19_60_geh` (cold walking 60 min), `19_15_geh` (cold walking 15-min bouts),
and the same three at 23 °C.

![Comfort by body region and condition, with significance brackets](docs/figures/rkl/S_E_Behaglichkeit_Sig_.png)

*Comfort ratings for all 16 body regions across the four conditions. The
largest condition effects sit in the lower extremities — the basis of the
paper's "walking raises sensation in the legs without reducing comfort"
claim.*

![Preferred temperature by condition](docs/figures/elb/Q_wuensch_temp.png)

*Preferred ("wished") temperature per participant and condition. The means
show the ~2–3 °C drop when walking (19.2 °C / 19.8 °C) relative to sitting
(22.6 °C).*

![Correlation map of performance metrics](docs/figures/elb/performance-correlation-map.png)

*Correlations of pace, velocity and distance across the two duration formats.
Note the scale-direction effect: maximum and average tempo correlate +0.90
with each other but −0.77/−0.90 with velocity, because a lower "tempo" value
means a faster pace.*

## Climate-chamber environment (report figures)

The conditions were run in two parallel rooms, with **operative temperature
and relative humidity recorded by five sensors per room**. The figures below
come from the final report: each shows the five raw sensor traces, a 5-minute
mean, a ±1 SD band, and annotated mean / SD / min / max for the session.

![Operative temperature in the cold-sitting condition, right chamber](docs/figures/report/operative-cs-right.png)

*Cold-sitting (CS), right-hand room: mean **19.48 °C**, SD 0.70, range
18.40–23.40 °C. The chamber warms through the morning and is driven back
down in the afternoon — the set-point is a target, not a flat line.*

![Operative temperature in the cold-sitting condition, left chamber](docs/figures/report/operative-cs-left.png)

*Cold-sitting (CS), left-hand room: mean **19.32 °C**, SD 0.42, range
18.20–20.60 °C — visibly tighter than the right room, which matters when the
two rooms are compared as matched conditions.*

The same layout is reported for cold walking (`operative-cw-image4.png`),
warm sitting (`operative-ws-image6.png`) and warm walking
(`operative-ww-image7.png`). Across all four conditions, **walking produced
small but consistent increases in operative temperature and relative
humidity** — the microclimate signal of metabolic heat and sweat. The report
evaluates these series separately per room before pooling them, so a room
difference cannot be mistaken for a condition effect.

## Tooling and libraries

The analysis was developed in Jupyter/Colab with the standard scientific
Python stack:

| Library | Role in this study |
|---|---|
| `numpy`, `pandas` | data handling, condition coding, group means/SD |
| `scipy.stats` | Shapiro–Wilk normality, paired `ttest_rel`, `wilcoxon`, `spearmanr`, `f_oneway`, `friedmanchisquare` |
| `statsmodels` | `AnovaRM` (repeated-measures ANOVA), `pairwise_tukeyhsd`, `multipletests` (Bonferroni) |
| `matplotlib`, `seaborn` | all exported figures (bar panels, heatmaps, correlation maps) |
| `scikit-bio` | distance-matrix / diversity-style analyses on the sensor series |
| Jupyter + Google Drive mount | notebooks ran in Colab; Drive held the source workbooks |

## A representative code snippet

Normality first, then the appropriate paired test — this is the pattern used
throughout the questionnaire notebooks (`notebooks/questionnaire/Q_.ipynb`):

```python
import pandas as pd
from scipy.stats import shapiro, ttest_rel, wilcoxon

df = pd.read_excel(
    "Digitalisierung_Laufband_Daten.xlsx",
    sheet_name="Questioannaire",
)
cols = ["19_sitz", "19_60_geh", "19_15_geh",
        "23_sitz", "23_60_geh", "23_15_geh"]
df[cols] = df[cols].apply(pd.to_numeric, errors="coerce")

# 1. check normality per condition
for name in cols:
    stat, p = shapiro(df[name].dropna())
    print(f"{name}: W={stat:.3f}, p={p:.3f}")

# 2. paired comparison with effect size (19 °C sitting vs. 60-min walking)
a, b = df["19_sitz"], df["19_60_geh"]
if shapiro(a).pvalue > 0.05 and shapiro(b).pvalue > 0.05:
    stat, p = ttest_rel(a, b)
else:
    stat, p = wilcoxon(a, b)

diff = b - a
cohens_d = diff.mean() / diff.std(ddof=1)
print(f"stat={stat:.3f}, p={p:.3f}, Cohen's d={cohens_d:.3f}")
```

## Questionnaire development

The subjective instrument was built as part of the study, not taken off the
shelf: 16 body regions, sweating score, expected/wished/preferred
temperatures, personal thermal factors and open feedback. Its development,
analysis and findings are summarised in
[`docs/QUESTIONNAIRE-DEVELOPMENT.md`](docs/QUESTIONNAIRE-DEVELOPMENT.md).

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
