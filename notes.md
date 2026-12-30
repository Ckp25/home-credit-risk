# Notes of progress and observations. 
1 SK_ID_CURR - unique id. Not useful for modelling.
2 TARGET - Target, binary 0 or 1. If someone will default or not. 
These two are id and target. 

All numbers here are from application_train (307,511 rows).

QUICK REASONS TO DROP A COLUMN:
1. No variation, almost everyone has the same value.
2. No difference in default between the groups.
3. It duplicates another column.

HOW I'M WORKING:
Explore in pandas, rewrite one analysis a day in SQL, and keep SQL for the final feature files.

TARGET, more detail:
Checked: the wording in the data dictionary. 1 means the client paid more than X days late on at least one of the first Y installments. So it's not "never repaid".
TODO: write my own one line definition of default here.
Found: only about 8% are 1. Predicting that nobody defaults would already score about 92%, so accuracy is a bad metric here.
Limitation: the rows only have people who were given a loan. Rejected applicants are missing (this is called reject inference).

HIDDEN MISSING VALUES:
Found: some missing values are disguised as normal ones, so null_percentage doesn't catch them.
DAYS_EMPLOYED = 365243 is about 1,000 years. These are pensioners and unemployed people.
CODE_GENDER = XNA, 4 rows.
Fix for days: NULLIF the 365243, then divide by -365.25 to get years.

NAME_COTRACT_TYPE
About 90% cash, 10% revolving, nothing missing.
Cash loans default more: 8.3% vs 5.5%. Both groups are big enough to trust that gap.
Counts: 278,232 cash, 29,279 revolving.
All 278 rows with missing AMT_GOODS_PRICE are revolving loans.
Still open: one model for both products, or cash loans only?

GENDER:
Men defaulted more than women, and women applied for more loans too. 
F: 202,448 (7.0% default). M: 105,059 (10.1%). XNA: 4 rows. So about 66% women.
My first thought was to drop the 4 XNA rows. Leaning towards keeping them and just leaving them out of fairness checks.
Leaning: keep gender out of the model, use it only for fairness checks.

CAR and HOUSE:
Having one shows lower default rate but car's could be explained through gender based ownership. 
My guess was that the house would matter more. The car had the bigger gap: 8.5% without vs 7.2% with. House was 8.3% vs 8.0%.
Split by gender:
- F: no car 7.3%, car 5.8%
- M: no car 12.5%, car 8.3%

So gender doesn't explain the car gap away, it was hiding part of it. The gap is bigger inside each gender than overall, because 57% of men own a car vs 22% of women, and men default more (confounding).
The car flag is also a mild proxy for gender.

CNT_CHILDREN:
Found: 0 kids 7.7% (215,371), 1 kid 8.9% (61,119), 2 kids 8.7% (26,749), 3 kids 9.6% (3,717), 4 kids 12.8% (429). After that the groups are too small to trust.
Guess, not tested: pensioners could explain why 0 kids looks safer.
Leaning: come back to it later for affordability, with 3+ as one group.

AMT_INCOME_TOTAL:
Found: median 147,150, 99% are under 472,500, but the max is 117,000,000. That one is a labourer borrowing 562,491 who defaulted, so almost certainly a typo.
The histogram is spiky, probably because people report rounded incomes.
Weak on its own: about 8 to 9% default for most groups, about 6% at the top.
Leaning: cap at the 99th percentile before making any ratios, with the cap set on training data only.

AMT_CREDIT:
Found: it's a hump, not a line. Default % from smallest to biggest loans (10 groups): 6.7, 7.8, 8.2, 10.0, 9.6, 10.5, 8.5, 7.1, 6.9, 5.3.
My reasoning: bigger loans are not given to poorer people, so big loans look safe because of who gets them.
Leaning: use bands if I do logistic regression, since one straight line can't fit a hump.

LOAN vs INCOME:
My theory: the payment compared to income matters more than the raw loan size.
Half right.
- Installment / income mostly climbs, roughly 7.1% to 8.8% (read off the chart). Shape makes sense but it's weak.
- Loan / income is a flatter hump, about 6.9% to 9.2%.

LOAN vs GOODS PRICE (LTV):
AMT_CREDIT / AMT_GOODS_PRICE. Cash loans only, because 99% of revolving loans have price equal to credit.
Found: default goes up when the loan is much bigger than the price.
- under 1.15: 6.8%
- 1.15 to 1.20: 8.9%
- 1.20 to 1.40: 11.2%
- 1.40 and up: 15.5%

Still open: 1.05 to 1.10 is safer (5.3%, 25,468 people) and I don't know why. Checked loan length, that didn't explain it.

LOAN LENGTH (rough):
AMT_CREDIT / AMT_ANNUITY. Only a rough length because the interest rate is mixed in.
Found: also a hump. 6.2% at 5 to 10, about 9 to 10% from 10 to 25, 5.2% at 35 to 40.

OCCUPATION_TYPE:
Found: 96,391 missing, and missing means two different things.
- 55,357 are pensioners, so it's not applicable (5.4% default)
- the rest are mostly working people, so it's unknown (9.1% for Working)

Strong proxy for gender: accountants are 97% women, drivers 5%.
Leaning: leave it for later, then test if the gain is worth the fairness cost.

NAME_INCOME_TYPE:
My idea: group the tiny categories.
Leaning: keep Unemployed separate. Only 22 people, but 36% default, so it could be a manual review rule. Too few to trust the exact number.

COLUMNS I MIGHT DROP:
Leaning only, not final. 47 building columns, 20 document flags, 4 social circle columns.

AMT_ANNUITY:
This is the EMI, the fixed regular payment.
Found: another hump (read off the chart). About 7% at the low end, peak about 10% in group 7 of 10, under 6% at the top.
It moves a lot with loan size: correlation of credit vs EMI is 0.77, credit vs goods price is 0.987.
Leaning: keep AMT_CREDIT in bands and drop raw goods price and raw annuity. Goods price is still inside LTV, and annuity is still inside installment / income and loan / installment. This avoids multicollinearity in logistic regression.

NAME_TYPE_SUITE:
Found: the big groups are all between 7.4% and 8.2%, so it barely tells me anything.
Other_B is 9.8%, but that's only 1,770 people (plus or minus about 1.4 points) and the dictionary doesn't say what it means.
Missing: 1,292 people, 5.4% default.
Leaning: drop it.
Still open: are the missing ones revolving loans? Not checked.

MARGIN OF ERROR (rule of thumb for small groups):
2 * sqrt(rate * (1 - rate) / people)
This is the plus or minus on one group's default rate. The smaller the group, the less I trust it.

NAME_EDUCATION_TYPE:
My guess: lower education means higher default. Correct.
- lower secondary: 10.9% (3,816)
- secondary: 8.9% (218,391)
- incomplete higher: 8.5% (10,277)
- higher: 5.4% (74,863)
- academic degree: 1.8%, but only 164 people

Leaning: leave it for later, then test if the gain is worth the fairness cost.

NAME_FAMILY_STATUS:
Found: married 7.6%, single 9.8%, civil marriage 9.9%, separated 8.2%, widow 5.8%. Unknown is only 2 people.
Not sure what civil marriage means here. Hunch: couples who aren't registered. It behaves like single.
Decided: keep civil marriage separate for now.
Leaning: use family status for fairness checks only.

Widow test:
My theory: widows are older, so they are pensioners, so they default less.
Checked: they are older (median age 59) and 58% are pensioners. But without pensioners they only go from 5.8% to 6.0%, so being a pensioner is not the reason. Age itself is the better suspect.
Others without pensioners: single 10.5%, civil marriage 10.4%, separated 8.7%, married 8.0%.
Age isn't everything either. Married and civil marriage are only 2 years apart in median age (43 vs 41) but the gap is still there.

DAYS_BIRTH (age):
Found: the cleanest slope so far. Default falls in every group from youngest to oldest, about 11.5% down to about 5% (read off the chart).
Decided: use age in the main model where it's allowed, as one factor among many, so a strong young applicant can still get approved. Also run a version without age to see how much it adds.
Rule to respect: US Regulation B 1002.6(b)(2) allows age in a statistically sound scoring system, as long as elderly applicants are not marked down for it. https://www.consumerfinance.gov/rules-policy/regulations/1002/6/
To do: check that older applicants never lose points for age.

NAME_HOUSING_TYPE:
My guess: people who don't own a home default more, mostly because of age and partly because of EMI vs income.
Default rate overall, then under 40 / 40 and over:
- house or apartment: 7.8% (272,868, about 89%), 10.0% / 6.4%
- with parents: 11.7% (14,840), 11.9% / 10.3%
- municipal: 8.5% (11,183), 10.9% / 7.3%
- rented: 12.3% (4,881), 13.0% / 10.6%
- office: 6.6% (2,617), 7.5% / 5.7%
- co-op: 7.9% (1,122), 9.9% / 5.0%

Partly right. Only renters and people living with parents clearly default more.
Age explains part of it. EMI vs income doesn't, it's 0.15 to 0.16 for every type.
Housing still matters inside each age group, so leaning towards keeping it.
Careful: the two age bands are wide, and I haven't checked how many people are in each one. Also "House / apartment" doesn't say the person owns it.

JOB LENGTH vs AGE:
Default % by age and years in current job. 55,374 people without a job are left out.

| age | under 2 | 2 to 5 | 5 to 10 | 10+ |
|---|---|---|---|---|
| 18-24 | 12.8 | 11.7 | 11.3 | empty |
| 25-34 | 12.3 | 11.6 | 8.5 | 7.0 |
| 35-44 | 11.0 | 9.7 | 7.2 | 5.7 |
| 45-54 | 9.7 | 8.5 | 6.6 | 4.8 |
| 55+ | 7.0 | 7.3 | 5.6 | 3.6 |

My reading:
- left to right (same age, longer job): default falls. Only exception is 55+, 7.0 to 7.3.
- top to bottom (same job length, older): default falls.
- diagonals from upper right to lower left look similar, but that's not a rule.

From 25 up, 10+ years in a job roughly halves the default rate compared to under 2 years. The effect is similar at each age, so probably no interaction term needed.
Leaning: keep both.
Idea to test: years_employed / age.

Pandas gotcha: pd.NA turned the column into object dtype and broke pd.cut. Use np.nan for number columns.

OWN_CAR_AGE:
Blank means no car.
Found: default climbs with car age, from about 5 to 6% (2 to 7 years) to about 9% (over 12 years).
I picked 10 years as the cutoff:
- newer car (10 or less): 6.0% (58,307)
- older car: 8.8% (42,936)
- no car: 8.5% (202,924)
- 60+ years: 8.4% (3,344). Age unclear, they pile up near 64. Maybe a placeholder, not explained.

So an old car is about the same as no car.
Leaning: one feature, has_newer_car, instead of FLAG_OWN_CAR and OWN_CAR_AGE.
Still open: is it the car, or just income?

CONTACT FLAGS:
- FLAG_MOBIL: only one zero.
- FLAG_CONT_MOBILE: 574 zeros, no difference in default.
- FLAG_EMAIL: 7.9% vs 8.1%, no real difference.
- FLAG_EMP_PHONE: 55,386 zeros (5.4% default), almost the same as the 55,374 people without a job. So it's just a copy of employment status.

Leaning: drop all four.
FLAG_WORK_PHONE (1: 9.6%, 0: 7.7%) and FLAG_PHONE (1: 7.0%, 0: 8.5%) have real gaps, in opposite directions.
Still open: what they mean. The dictionary says "home phone" for both of them.

ADDRESS MISMATCH (1 = different):
- registered vs living city: 12.2% vs 7.7% (24,039 people with a mismatch)
- registered vs work city: 10.6% vs 7.3%
- living vs work city: 10.0% vs 7.7%
- region versions are weak, gaps of only 0.3 to 1.2 points

Guess, not tested: pensioners make the two work gaps look bigger than they are.
Leaning: keep REG_CITY_NOT_LIVE_CITY only. Work city ones later, drop the region ones.

REGION RATING:
Home Credit's own score for the area. How they made it isn't documented.
Found: 1 is 4.8%, 2 is 7.9%, 3 is 11.1%. The two versions correlate 0.95.
Decided: never use both in the logistic model. If I use one, it's the W_CITY one.
Leaning: test it later, because it judges the area and not the person (redlining risk).

CORRELATION WITH TARGET:
Correlation with a yes/no target looks tiny even for useful columns. Region rating is only 0.06 but default more than doubles from 1 to 3. It also underrates humps.
So trust default rate per group plus the counts, not correlation alone.
Ranking:
- EXT_SOURCE_3: -0.179
- EXT_SOURCE_2: -0.160
- EXT_SOURCE_1: -0.155
- age: -0.078
- employment_years: -0.075

Raw DAYS_EMPLOYED gives -0.045, which is the wrong sign because of 365243.

MANY WEAK FEATURES:
My question: what's the use of so many weak features?
Weak but separate signals add up. Age alone goes from 4.9% to 11.6%, job length alone from 4.6% to 11.5%, both together from 3.6% to 12.8%.
The gap between logistic regression and LightGBM will show how much interactions matter.

MONOTONIC CONSTRAINTS (LightGBM):
Forces the risk to move one way only.
Fits age, years employed and LTV. Doesn't fit the humps (loan size, EMI, loan / installment).

EXTERNAL SCORES (EXT_SOURCE_1, 2, 3):
Found: they barely overlap (correlations 0.21, 0.19, 0.11), so no multicollinearity problem.
EXT_SOURCE_1 correlates 0.60 with age and is 56% missing.
Average score, women vs men:
- EXT_SOURCE_1: 0.546 vs 0.407
- the other two: 0.516 vs 0.511 and 0.514 vs 0.505, almost no gap

My concern: these are third party scores and the source isn't documented. A bank is still responsible for the vendor scores it uses.
Leaning: keep 2 and 3, test 1 later.

FAIRNESS TEST ON EXT_SOURCE_1:
Default rate by score band, low to high.

| band | F default % | M default % | F count | M count |
|---|---|---|---|---|
| 1 (low) | 15.3 | 14.1 | 11,602 | 15,225 |
| 2 | 9.0 | 8.3 | 17,122 | 9,704 |
| 3 | 6.2 | 6.7 | 19,323 | 7,503 |
| 4 | 4.7 | 5.1 | 20,815 | 6,013 |
| 5 (high) | 2.9 | 4.1 | 22,778 | 4,046 |

TODO: write what this means in my own words.

MODEL vs POLICY:
The model estimates the risk. Policy decides what to do about it.
Protected traits stay out in both directions, so not to reject someone and not to favour them either.
Age is the one exception, see DAYS_BIRTH for the rule.

PLAN FOR THE MEMO:
One table comparing model versions on Gini and on the approval gap between men and women. Nothing measured yet.
- main
- main + EXT_SOURCE_1
- main + region
- main + occupation
- main + education
- main without age


BUREAU (bureau.csv):
One row is one past loan with another lender, not one person. 1,716,428 loans, 305,811 people, going back 8 years at most.
So everything has to be squashed to one row per person BEFORE joining to application. Joining first copies the applicant once per loan, and AVG(TARGET) becomes a default rate per loan, not per person.
All default rates below are on application_train. 42,320 people in bureau aren't in it, most likely they're Kaggle's test set.

NO BUREAU RECORD:
My guess: riskier, partly because they're younger.
Found: 44,020 applicants (14.3%) have no record. They default about 10.1% vs 7.8%.
Half right. They are riskier, but age barely explains it: the gap is about 2.4 points overall and still about 2.2 at the same age. It shows up in every age band.
Leaning: one has_bureau_record switch for the whole file. Don't fill missing people with 0 and leave it there, 0 recent loans means something else (5.8% default).
Still open: how much they overlap with the 41,500 people with blank AMT_REQ_CREDIT_BUREAU columns.

LOANS IN THE LAST YEAR:
My idea: many loans in a short time means someone is scrambling for cash. Picked 365 days before looking at TARGET.
Found: climbs at every step.

| recent loans | people | default % |
|---|---|---|
| 0 | 111,729 | 5.8 |
| 1 | 81,591 | 7.7 |
| 2 | 40,344 | 9.1 |
| 3 | 16,979 | 11.2 |
| 4 | 6,994 | 13.4 |
| 5+ | 5,854 | 18.1 |

Better than the average gap between loans, which hides a sudden burst.
Leaning: keep as a plain number, capped at 5.

CARD USE (utilisation):
Total card debt / total card limit, active cards only.
My guess: not used is safest, heavy use is a red flag. Correct.

| card use | people | default % |
|---|---|---|
| not used | 36,416 | 4.8 |
| up to 30% | 14,255 | 5.9 |
| 30-70% | 23,278 | 7.5 |
| 70-100% | 47,885 | 11.4 |
| over limit | 9,286 | 16.6 |

Only covers 131,120 applicants (43%), so it needs its own has_usable_card switch.
AMT_CREDIT_SUM is used as the full card limit. AMT_CREDIT_SUM_LIMIT looks like the credit left to use: debt + limit = full amount on at least 68% of active cards where the limit is above 0. Likely, not proven.

OVERDUE:
CREDIT_DAY_OVERDUE is days late on application day only (DPD), not over the loan's life. Only 0.25% of loans are above 0.
AMT_CREDIT_MAX_OVERDUE looks back over the loan's life, but is 65.5% blank. Blank isn't the same as 0, because 470,650 loans have a real 0.
Ever overdue is about 9.5% vs 6.8% for never. The amount barely matters.
My point: compare over the same time frame. So only loans taken in the last 365 days:

| recent loans | never overdue | not reported | overdue |
|---|---|---|---|
| 1 | 7.4 | 7.4 | 14.4 |
| 2 | 8.6 | 8.7 | 14.9 |
| 3+ | 11.6 | 13.6 | 20.4 |

One recent loan that went overdue is worse than 3+ that didn't (14.4 vs 11.6).
Leaning: keep "overdue on a recent loan" (8,960 people, about 16.6%), drop "ever overdue". The effect is similar in each row, so probably no interaction term needed.

LOAN TYPE:
My guess: microloans are riskier, people who need cash for everyday things. The risk is right, the reason isn't proven.
- microloan: 20.1% (3,499)
- car loan: 5.8% (19,575)
- mortgage: 5.2% (14,325)

Age doesn't explain microloans (median 45) or mortgages (median 37).
Guess, not tested: mortgage and car lenders already checked these people carefully.
Leaning: keep all three as flags. Microloan is rare, so it won't move AUC much.

CLOSED LOANS:
Without credit cards, and only loans with sensible dates.
Found: no closed loans 10.6%. Among people who were never late: 1 loan 8.2%, 2-3 loans 7.0%, 4-7 loans 6.8%, 8+ loans 6.9%. Flat after about 2.
Finishing loans is a good sign and taking new ones is a bad sign, so total number of loans would mix the two.
Leaning: none / 1 / 2+. Check what it adds on top of age.

DEBT TO INCOME:
Total debt on active loans / income.
Found: no debt 5.2%, up to 0.5x 7.8%, over 5x 9.3%. Most of the jump is between no debt and any debt.
Unknown debt is 7.1% (10,636), so it gets its own group.
Leaning: weak candidate. Check if it adds anything once card use is in.

IDEAS THAT DIDN'T WORK:
- Share of closed loans that ended 30+ days late. Being late on some loans wasn't riskier than never being late (6.4% to 6.6% vs 7.3%). Over 50% late was 9.1%, but only 7,039 people. Comparing people with a similar number of closed loans didn't explain it.
- Bad debt status: only 21 loans.

BUREAU COLUMNS TO DROP:
- DAYS_CREDIT_UPDATE: goes up to +372, which is after the application (leakage).
- AMT_ANNUITY: 71% blank.
- AMT_CREDIT_SUM_LIMIT: see card use.
- CREDIT_CURRENCY: probably almost all one currency. Not counted yet.

Not tested against TARGET: oldest loan, Sold status, CNT_CREDIT_PROLONG.
Sold loans were overdue at some point more than twice as often as closed ones (45.7% vs 21.2%, where reported).

MY PREDICTION BEFORE TESTING WITH EXT_SOURCE:
The rates above are one feature at a time and many will overlap. The real test is the AUC each one adds on top of age, phone, ID and EXT_SOURCE_2 and 3.
I think the weaker, less obvious features won't be inside EXT_SOURCE, so they'll add the most.
My 3: has_bureau_record, debt to income, mortgage / car loan flags.
I'd be wrong if card use and recent loans still add more than these.


BUREAU BALANCE (bureau_balance.csv):
One row is one past loan in one month. Status 0 = not late, 1 to 5 = later and later (5 also means sold or written off), C = closed, X = unknown.
Covers 92,231 applicants (30%), so it's an add-on.
C and X are 71% of rows, so don't count them as good months.
Found, last 12 months: never late 7.7%, late in 1 month 10.8%, late in 2+ months 12.7%, over 30 days late 11.2% (only 2,321 people). How often matters more than how late.
It catches people the "overdue on a recent loan" flag misses: 7.5% vs 10.8% among those without the flag.

MODEL TABLE:
One row per applicant, 307,511 rows. Bureau and bureau_balance are squashed first, then left joined to application.
Blanks: really zero = 0. Doesn't apply = 0 plus a switch. Unknown = median plus a switch, learned from the training part only.
Split 80/20 on TARGET. All scores below are 5-fold cross-validation on the training part. The test part is untouched.
Humps (loan amount, income, debt to income) are split into 10 bands.
CODE_GENDER is in the table for fairness checks only, never as a feature.

FIRST LOGISTIC MODELS:
| features | AUC | default % if safest 80% approved |
|---|---|---|
| external scores only (2 and 3) | 0.7105 | 5.51 |
| small (12 columns) | 0.7330 | 5.22 |
| everything | 0.7395 | 5.12 |
| no external scores | 0.6907 | 5.86 |

Approving everyone is about 8.1%.
Small = EXT_SOURCE_2 and 3, card use, job length, loan to price, revolving, loan amount, age, closed loans, and the switches they need.
Bureau adds 0.0403 to application alone, but only 0.0076 once the external scores are in. So those scores already cover about 80% of it.
Going without external scores costs about 0.049 AUC, or about 7 more defaults per 1,000 approved loans compared to everything.
Limitation: everyone here was already approved by Home Credit, so this isn't what would happen with all applicants.

WHAT EACH BUREAU FEATURE IS WORTH:
AUC lost when it's removed.

| feature | with external scores | without |
|---|---|---|
| card use | 0.0026 | 0.0085 |
| recent loans | 0.0001 | 0.0056 |
| closed loans | 0.0005 | 0.0033 |
| mortgage / car | 0.0009 | 0.0018 |
| overdue on a recent loan | 0.0004 | 0.0018 |
| debt to income | 0.0010 | 0.0015 |
| late months | 0.0000 | 0.0010 |
| microloan | 0.0009 | 0.0009 |
| has bureau record | 0.0003 | 0.0006 |

My prediction was has_bureau_record, debt to income and mortgage / car. Two of the three held up, but card use still beat them all.
A strong feature on its own isn't always useful in the model. Recent loans goes from 5.8% to 18.1%, but the external scores already know it, except for people with 5+ (18.2% actual vs 14.6% predicted).

BUILDING IT STEP BY STEP:
My idea: start from the external scores, look at what they get wrong, then add the feature that explains it.
Compare actual vs predicted default rate per group, not the correlation with the residuals.
Added to external scores + card use, one at a time: job 0.0080, loan to price 0.0066, loan amount 0.0039, age 0.0035. Everything else was 0.0020 or less.
No single feature moves AUC much, but together they do: 0.7105 to 0.7395.

COME BACK TO:
Redo the bureau features in pandas or polars to get to know the data better.
