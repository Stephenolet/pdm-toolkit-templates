# PDM Household Questionnaire Template

Basic-needs cash programme. Adapt the wording, codes and recall periods before use, and translate and back-translate into the languages used for interviews.

## Enumerator instructions

Introduce yourself, read the consent statement and record the answer before asking anything else. If the respondent declines, thank them and end the interview. Interview the person who collected the cash or, if absent, another adult who knows how the cash was used. Read the options only where the question says so.

## Section A. Interview details

| Code | Question | Type | Response options |
| --- | --- | --- | --- |
| A1 | Interview date | date | Recorded automatically |
| A2 | Enumerator ID | text | Assigned code |
| A3 | Site | select one | From site list |
| A4 | Zone or village | select one | Filtered by A3 |
| A5 | Case ID from the beneficiary list | text | Must match the sampling log |
| A6 | Was this household on the primary list or a replacement? | select one | 1 Primary; 2 Replacement |
| A7 | Consent given | select one | 1 Yes; 0 No (end interview) |

## Section A2. Household profile

| Code | Question | Type | Response options |
| --- | --- | --- | --- |
| A8 | Sex of respondent | select one | 1 Female; 2 Male |
| A9 | Age of respondent (years) | integer | 18 to 110 |
| A10 | Relationship to household head | select one | 1 Head; 2 Spouse; 3 Child; 4 Other relative; 5 Other |
| A11 | Number of household members | integer | 1 to 30 |
| A12 | Members aged under 5, 5 to 17, 18 to 59 and 60 or older | integer x 4 | Must add up to A11 |
| A13 | Does any member have difficulty seeing, hearing, walking, remembering, self-care or communicating? | select one | 1 Yes; 0 No |

Validation: the age groups in A12 must sum to A11.

## Section B. Receipt and targeting

| Code | Question | Type | Response options |
| --- | --- | --- | --- |
| B1 | Did your household receive cash in the last distribution? | select one | 1 Yes; 0 No (go to B9) |
| B2 | How did you receive it? | select one | 1 Mobile money; 2 Cash in hand; 3 Bank or agent; 4 Other |
| B3 | How much did you receive? | integer | Local currency |
| B4 | Was this the amount you expected? | select one | 1 Yes; 2 Less; 3 More; 99 Did not know |
| B5 | How long did it take to reach the collection point (minutes)? | integer | 0 to 600 |
| B6 | How much did you spend on transport to collect it? | integer | Local currency |
| B7 | Did anyone ask you for money, goods or a favour to receive the cash? | select one | 1 Yes; 0 No; 98 Prefer not to say |
| B8 | If yes, who asked? | select one | 1 Staff; 2 Agent; 3 Community leader; 4 Other; 98 Prefer not to say |
| B9 | If not received, why not? | select multiple | Not informed; Could not reach the point; Problem with ID or SIM; Other |

## Section C. Use of cash

| Code | Question | Type | Response options |
| --- | --- | --- | --- |
| C1 | What did the household spend the cash on? | select multiple | Food; Health; Education; Rent or shelter; Water; Hygiene items; Debt repayment; Livelihood inputs; Savings; Other |
| C2 | Which item took the largest share? | select one | From C1 |
| C3 | Who decided how the cash was spent? | select one | 1 Respondent; 2 Spouse; 3 Jointly; 4 Other member |
| C4 | Could you buy what you needed in the local market? | select one | 1 All items; 2 Some items; 3 Few or none |

## Section D. Food consumption and coping

D1 to D8. In the past seven days, on how many days did the household eat: cereals and tubers; pulses; vegetables; fruit; meat, fish or eggs; milk and dairy; sugar; oil and fat? (0 to 7 each)

D9. In the past 30 days, did anyone in the household do any of the following because there was not enough food or money to buy food? For each item record: 10 No, did not need to; 20 No, already done and cannot continue; 30 Yes; 9999 Not applicable.

| Code | Strategy | Severity |
| --- | --- | --- |
| D9a | Sold household assets | Stress |
| D9b | Borrowed money or food | Stress |
| D9c | Reduced spending on health or education | Crisis |
| D9d | Sold productive assets or tools | Crisis |
| D9e | Begged | Emergency |
| D9f | Sold the house or land | Emergency |

## Section E. Protection and safety

| Code | Question | Type | Response options |
| --- | --- | --- | --- |
| E1 | Did you feel safe during registration? | select one | 1 Yes; 0 No; 98 Prefer not to say |
| E2 | Did you feel safe while collecting the cash? | select one | as E1 |
| E3 | Did you feel safe after receiving it, including at home? | select one | as E1 |
| E4 | Did receiving cash cause tension in the household or community? | select one | 1 Yes; 0 No; 98 Prefer not to say |
| E5 | Were you treated with respect by programme staff? | select one | 1 Yes; 0 No |
| E6 | If you felt unsafe at any point, what happened? (record only what the respondent chooses to share; offer referral) | text | Free text |

If the respondent reports a safety concern, follow the referral procedure. Do not probe for details of violence.

## Section F. Satisfaction and feedback

| Code | Question | Type | Response options |
| --- | --- | --- | --- |
| F1 | How satisfied are you with the amount? | select one | 5 Very satisfied to 1 Very dissatisfied |
| F2 | How satisfied are you with the timing? | select one | as F1 |
| F3 | How satisfied are you with the delivery method? | select one | as F1 |
| F4 | Do you know how to give feedback or make a complaint? | select one | 1 Yes; 0 No |
| F5 | Have you used it? If yes, did you get a response? | select one | 1 Not used; 2 Used, response received; 3 Used, no response |

## Section G. Outcomes

| Code | Question | Type | Response options |
| --- | --- | --- | --- |
| G1 | How much of your household's basic needs did the cash cover? | select one | 5 All; 4 Most; 3 About half; 2 Some; 1 None |
| G2 | Has your household's safety and dignity improved since receiving cash? | select one | 3 Much better; 2 A little better; 1 No change; 0 Worse |
| G3 | Did the cash reduce the need to use the coping strategies in D9? | select one | 1 Yes; 0 No |

## Section H. Enumerator close

H1. Any problem during the interview (interrupted, respondent distressed, others present)? H2. Referral offered? H3. GPS reading and accuracy (only where the data protection plan allows location capture).
