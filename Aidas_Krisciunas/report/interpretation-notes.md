# Interpretation notes

Working notes for the author. This file is not part of the PDF and is not part
of the submission. Use it to check the argument, then write the report sections
in your own words.

Every number below comes from `results/*.json`. The pipeline rebuilds them.

## The argument in five points

1. Hours are not one number. They bunch at the full-time norm, spread widely
   below it through part-time work, and have a thin long-hours tail.
2. Workplaces differ, but composition explains more than the workplace does.
   Worker and job characteristics explain 81% of the variance in weekly hours.
   Local units add 5.4 points, which is 29% of what composition leaves
   unexplained.
3. The gender gap is 2.03 weekly hours at the mean. It is a lower-tail
   phenomenon: 1.84 hours at p10, 3.91 at p25, zero at the median and above.
4. Contract type is the mechanism. Part-time composition explains 1.93 of the
   2.03 hours, or 95%. Equalising part-time rates would close 94%.
5. Wages are not the mechanism. The hours-wage correlation is -0.007 overall
   and -0.103 within units. The negative within-unit coefficient is small next
   to the part-time coefficient of -23.3 hours.

## Numbers you can quote, with their source

Distribution (`results/descriptives.json`, `results/data_profile.json`,
`results/extended.json`):

- Weighted mean 38.3 weekly hours; median 42.1; monthly mean 166.6.
- 39.3% of weighted employees work exactly 183 hours in October.
- 27.0% work below 183; 33.7% above; 3.5% above 200; 4.5% above 45 weekly.
- 4.2% report any overtime hours.
- Part-time share is 16.6% weighted. Full-time mean 42.3 weekly, part-time
  mean 18.4.
- Women 20.6% part-time, men 12.3%.

Firms (`results/descriptives.json`, `results/data_profile.json`,
`results/extended.json`):

- 4,446 local units. Unit means: p10 24.7, p90 42.3 weekly; SD 8.3.
- 45% of the variance in hours is between units.
- Median within-unit SD is 4.5 weekly hours.
- R-squared: composition 0.811; composition plus unit effects 0.866;
  increment 0.054, or 28.8% of the residual variance.

Gender (`results/decomposition.json`, `results/extended.json`,
`results/rif_robustness.json`):

- Women 37.36 weekly hours, men 39.39; gap 2.03 (8.8 monthly).
- Quantile gaps: p10 1.84, p25 3.91, p50 0.00, p75 0.00, p90 0.00.
- Oaxaca: explained 2.08 (103%), unexplained -0.05.
- Contributions: part-time 1.93 (95%), occupation 0.22, education 0.07,
  age 0.03, tenure -0.08, firm size -0.05, industry -0.03.
- Gap by age: 2.08, 1.95, 1.80, 1.92, 2.66 for 14-29, 30-39, 40-49, 50-59,
  60+.
- Gap by education: 3.62 (G1), 1.75 (G2), 1.12 (G3), 1.00 (G4).
- Women's part-time rate by age: 22.5, 19.4, 16.9, 19.3, 30.4. Men's: 11.7,
  10.9, 10.4, 11.8, 20.8.
- Counterfactual: male part-time rate, women's conditional hours, +1.92
  weekly hours, gap 0.11, 94% closed.
- Robustness: male reference 2.15 explained; unweighted 1.97; alternative
  part-time definition 2.08. Part-time contribution stays 1.83 to 2.04.

Wages (`results/regressions.json`, `results/data_profile.json`):

- Correlation with log hourly earnings: -0.007 overall, -0.103 within unit.
- Coefficient overall -0.19 (SE 0.11, p = 0.08); within unit with part-time
  -0.99 (SE 0.12); within unit without part-time -2.73 (SE 0.28).
- Part-time coefficient -23.29 (SE 0.26).
- Within-unit R-squared: 2.1% for wages alone, about 76% for part-time alone.

## What each result means economically

### Bunching at 183 hours

The mass point is a schedule, not a preference. Employers set full-time norms,
and the wage contract is written against them. A smooth labour-supply model
predicts a continuous distribution of chosen hours. The spike says that most
workers cannot choose hours freely. This is the standard fixed-cost-of-work and
hours-constraint argument: the employer buys a block of time.

The thin upper tail (3.5% above 200 monthly hours) is the overtime margin. It is
small, so long hours are not the main source of dispersion in Lithuania. The
dispersion comes from the bottom.

### Part-time spread

Part-time jobs average 18.4 hours, less than half of full-time. The distribution
between 10 and 40 hours is where most of the variance lives. This is a demand
and supply story at once. Firms create part-time positions when the production
process has peaks, when opening hours are long, or when the wage bill must be
kept flexible. Workers accept them when full-time work is unavailable or when
care work competes for time.

### Firm differences

The between-unit share of 45% looks large. The regression result qualifies it.
Once you control for occupation, industry, firm size, education, age, tenure and
contract type, local units add only 5.4 points of R-squared. Read this as:
workplaces differ mainly because they employ different kinds of workers and
different contract mixes, not because identical workers get very different hours
in different firms. The 29% residual share is the part that may reflect genuine
firm policy: schedules, shift systems, overtime norms.

Do not claim that firms cause hours differences. A firm that offers part-time
jobs attracts workers who want part-time hours. Sorting and treatment look the
same in a cross-section.

### The gender gap

The mean gap of 2.03 hours is small next to the standard deviation, but it is
concentrated. At the median and above there is no gap, because both sexes are
almost entirely full-time there. At p25 the gap is 3.91 hours. The gap is
therefore about who falls below full-time, not about how long full-time workers
work.

The Oaxaca decomposition says contract type accounts for 95% of the mean gap.
The counterfactual says the same thing in a different way: give women the male
part-time rate and 94% of the gap disappears. Two methods, one answer. That
agreement is worth stating.

The unexplained part is -0.05 hours, essentially zero. Do not read this as proof
of equal treatment. It says that the measured characteristics, above all contract
type, account for the average difference. Unmeasured factors that correlate with
contract type are inside the explained part.

### The age pattern

This is the result that complicates the standard story. Part-time work among
women is not concentrated in the childbearing years. It is 22.5% at 14-29,
19.4% at 30-39, 16.9% at 40-49, then rises again to 30.4% at 60 and above. The
gap between women and men is present at every age.

Two readings are possible, and the data cannot separate them:

- Part-time work is a life-cycle pattern that starts before children and
  continues after them. Young women combine study with part-time jobs; older
  women reduce hours before retirement.
- The age bands are wide. The 30-39 band mixes childless workers and parents,
  so a childcare effect inside the band is invisible here.

Say both. A careful reader will ask whether the data contain children. They do
not. That is a limitation, not a finding.

### Education

The gap falls with education: 3.62 hours for the least educated, 1.00 for the
most. Part-time rates are high at both ends: 26.8% for women in G1 and 28.4% for
women in G4. The G4 pattern is different in kind. Highly educated women work
part-time at similar rates to men (25.0%), so their hours gap is small even
though part-time work is common. This suggests that part-time work among the
highly educated is more symmetric between sexes, and perhaps more often a
choice.

### Wages

The overall correlation is essentially zero. Within a workplace it is negative
and modest. The negative sign is consistent with several stories:

- Salaried jobs: monthly pay is fixed, so a longer month lowers the measured
  hourly rate.
- Overtime: extra hours are paid at a premium or not at all, which moves the
  hourly measure.
- Selection: low-hour jobs may pay a higher hourly rate to attract workers.
- Measurement: B43 is October earnings divided by October hours, so the two
  variables share the denominator.

The last point matters. A negative mechanical relation between hours and the
hourly wage is built into the ratio. Say this plainly. It is a good reason not
to over-interpret the within-unit coefficient.

The substantive point survives: the coefficient is -0.99 hours per log point,
against -23.3 for part-time. Contract type moves hours by an order of magnitude
more than pay does.

## Practical implications, with the number attached

1. The part-time margin is the policy lever. Women's part-time rate is 20.6%
   against 12.3%. Equalising it closes 94% of the mean gap. Childcare that
   matches working hours, and care for school-age children, act here.
2. The cost of a short schedule is the second lever. A part-time job averages
   18.4 hours against 42.3 full-time. If part-time jobs carried proportional
   pay, benefits and promotion prospects, shorter hours would cost less over a
   career. This is about the quality of part-time work, not its quantity.
3. The long-hours tail is small but real. 3.5% work more than 200 hours a month
   and 4.5% more than 45 hours a week. Overtime rules and enforcement matter for
   this group, and for the measurement of hourly pay.
4. Firm-level hours audits are cheap and informative. Because units add 5.4
   points of R-squared beyond composition, some workplaces do have distinctive
   schedules. A firm can compare its full-time and part-time hours, overtime and
   contract mix against the national distribution.
5. Do not promise that closing the gap raises output. The data say nothing about
   productivity. Keep the policy claims about hours and pay, not about growth.

## Weak points a grader may probe

- Why B32 divided by 4.345? October has 4.43 weeks. The conversion is a
  convenience and it is stated in the report. The monthly numbers are in the
  JSON for anyone who prefers them.
- Why not model selection into employment? The SES covers employees only. Women
  with low hours may be out of the sample, so the measured gap is a lower bound
  on the population gap if non-employed women would work fewer hours.
- Why is explained above 100%? The components sum to 2.08 against a gap of
  2.03, because the unexplained part is slightly negative. Rounding and the
  pooled reference produce this. Say it once, do not hide it.
- Is the Oaxaca decomposition causal? No. It is an accounting exercise at the
  mean, with a pooled reference. The detailed unexplained terms depend on the
  omitted category, so only the aggregate is interpreted.
- Why does part-time explain so much? Because part-time is a large hours
  difference (23.2 hours) applied to a modest rate difference (8.3 points).
  Show the arithmetic in words: 0.083 x 23.2 is about 1.9 hours.
- Why no RIF results in the report? The RIF mean gap at p10 differs from the
  raw quantile gap because of the mass point at 183 hours. The diagnostic is in
  `results/rif_robustness.json` and the decision not to table it is defensible.
  Be ready to explain this if asked.

## Writing plan

Use one paragraph per claim. Keep the order:

1. Motivation: two margins, why hours matter, three reasons.
2. Data and approach: variables, sample, the four methods, and why each fits.
3. Distribution: bunching, part-time spread, long-hours tail.
4. Firms: raw dispersion, then the regression qualification.
5. Gender: mean gap, lower tail, decomposition, counterfactual, age and
   education pattern.
6. Wages: weak correlation, ratio caveat, magnitude comparison.
7. Mechanisms: schedule, part-time demand and supply, sorting, wage setting.
8. Conclusions: the answer, the policy levers, the limits.

Sentences to avoid: "proves", "causes", "the effect of part-time on hours",
"women choose to work less". Replace with "is associated with", "is consistent
with", "accounts for".
