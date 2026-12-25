# PDM Data Analysis Plan Template

Basic-needs cash programme, one monitoring round. Replace the bracketed text and remove sections that do not apply.

## 1. Purpose and scope

This plan sets out how data from [round name] will be prepared, analysed and reported. It covers the household survey described in `questionnaire.md` for all sites in the round. Writing it before data collection means indicator definitions and methods are fixed in advance and are not chosen after seeing the results.

## 2. Analysis questions

1. Did the intended households receive the full transfer, on time and without paying anyone?
2. How did households use the cash, and who decided?
3. What share of households have acceptable food consumption, and how many relied on negative coping?
4. Did people feel safe and respected at each stage, and did cash cause tension?
5. Do recipients know how to give feedback, and are they satisfied with the amount, timing and method?
6. How do results differ by site, sex of respondent and disability status?

## 3. Data sources

The household survey (one record per household) and the beneficiary list used for sampling. Variable names follow `data-dictionary.csv`.

## 4. Data preparation and quality checks

Export the raw data and keep an untouched copy. Every cleaning step is done in code, so it can be repeated and reviewed. Checks before analysis:

| Check | Action |
| --- | --- |
| Case ID not on the sampling log | Query with the field team; exclude if not resolved |
| Duplicate case IDs | Keep the earliest complete record and log the others |
| Consent not given | Exclude from analysis; count in the response table |
| Household member age groups do not sum to household size | Flag; keep household size as reported |
| Amount received above entitlement | Query; check for data entry error |
| Food consumption days outside 0 to 7 | Set to missing |
| Interviews shorter than [x] minutes | Review with the supervisor |
| Replacement used without a recorded reason | Raise with the supervisor |

Report the number of records received, excluded (by reason) and analysed.

## 5. Indicators

| Indicator | Numerator | Denominator |
| --- | --- | --- |
| Received the full transfer | Amount matched entitlement | Households that received cash |
| Paid a fee or favour to access cash | Answered yes to B7 | Households that received cash |
| Spent cash on food | C1 includes food | Households that received cash |
| Acceptable food consumption | Food consumption score above 35 | All households interviewed |
| Used a negative coping strategy | Any D9 item coded 30 | All households interviewed |
| Felt safe at every stage | Yes to E1, E2 and E3 | All households interviewed |
| Treated with respect | Yes to E5 | All households interviewed |
| Knows how to give feedback | Yes to F4 | All households interviewed |
| Satisfied with amount | F1 coded 4 or 5 | All households interviewed |
| Cash covered most or all basic needs | G1 coded 4 or 5 | All households interviewed |

The food consumption score uses the weights 2 (cereals), 3 (pulses), 1 (vegetables), 1 (fruit), 4 (meat, fish, eggs), 4 (dairy), 0.5 (sugar) and 0.5 (oil). Poor is 21 or below, borderline 21.5 to 35 and acceptable above 35, unless the programme uses the higher thresholds advised where sugar and oil are eaten daily.

## 6. Disaggregation

Site, sex of respondent, sex of household head, disability in the household, household size group and, where the sample allows, primary versus replacement households.

## 7. Methods

Report percentages with 95% confidence intervals (exact binomial for small groups). Compare groups with chi-square or Fisher's exact test. Where an adjusted comparison is useful, use a modified Poisson model with a robust variance to estimate prevalence ratios, with predictors chosen in advance. If sampling fractions differ between strata, apply design weights. Compare rounds with a two-proportion test for independent samples, or a paired method if the same households were revisited.

Open text answers are coded into themes by two people working independently, who agree on differences.

## 8. Ethics and data handling

Analysis uses the cleaned dataset without names or phone numbers. Report no cell with fewer than five households where it could identify someone. Safety concerns raised in E6 are handled through the referral procedure, not the analysis.

## 9. Outputs and timeline

| Output | Responsible | Due |
| --- | --- | --- |
| Data quality summary | [MEAL officer] | [x] days after data collection ends |
| Indicator tables and charts | [Analyst] | [x] days |
| Draft report | [Analyst] | [x] days |
| Final report with management response | [Programme lead] | [x] days |
