## Rationale of Clojucture
In very high level , clojucture intends to provide building block utilities for structured products. Use case would be various depends on the users:
* Issuer/Originator
> They would interest in pool selection and waterfall design, bond sizing (aka structuring ) ~ to build a MBS/ABS
* Investor
> They would interest in bond cashflow since they are eventually holding the bond. The bond cashflow depends on the waterfall design and pool performance , investor would use assumptions to project cashflow of pools ,then base on waterfall design, distribute these cashflow to bonds.  ~ to invest a MBS/ABS
* Operation
> They would focus on regulatory reporting, asset tagging, ongoing deal monitoring. ~ to automate reporting/accounting process

While there are different trading/structuring/regulatory rules in each market, it is very hard to build an universal solution dedicate to certain user. Clojucture would use namespace `local` to accommodate country specific/market specific/product specific rules 