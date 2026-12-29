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

NOT CHECKED YET:
AMT_ANNUITY by itself.
