# Notes of progress and observations. 
1 SK_ID_CURR - unique id. Not useful for modelling.
2 TARGET - Target, binary 0 or 1. If someone will default or not. 
These two are id and target. 

All numbers here are from application_train (307,511 rows).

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

NEXT:
DAYS_EMPLOYED in bands, inside age groups.
