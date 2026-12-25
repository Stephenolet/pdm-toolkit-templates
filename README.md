# Post-Distribution Monitoring Tool Kit for Cash Programmes

This repository holds generic templates for a post-distribution monitoring (PDM) round in a basic-needs cash programme. They were adapted from field tools and stripped of project names, locations, codes and transfer values. Use them as a starting point and adjust them to your programme, context and data protection rules.

## Contents

| File | What it is |
| --- | --- |
| `questionnaire.md` | Household questionnaire in eight sections, with skip rules and response codes |
| `data-analysis-plan.md` | Analysis plan covering indicators, methods, disaggregation and outputs |
| `data-dictionary.csv` | Variable names, labels, types, allowed values and the indicator each one feeds |
| `dqa-checklist.md` | Data quality checklist and action log for supervisors |
| `sampling-log-template.csv` | Columns for recording the sample draw and any replacements |

## How the pieces fit

The questionnaire, data dictionary and analysis plan share the same variable names, so a form built from the dictionary feeds the analysis plan without renaming. The sampling log records which households were drawn and in what order, which lets a reviewer check that replacements followed the plan.

Analysis scripts that use the same structure are in the companion repository `pdm-analysis-toolkit-demo`.

## Licence and citation

Released under the MIT License. Citation details are in `CITATION.cff`.
