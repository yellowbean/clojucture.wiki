## Rationale of Clojucture
In very high level , clojucture intends to provide building blocks utilities for structured products. Use case would be various depends on the users:
* Issuer/Originator
> They would interest in pool selection and waterfall design, bond sizing (aka structuring ) ~ to build a MBS/ABS deal
* Investor
> They would interest in bond cashflow since they are eventually holding the bond. The bond cashflow depends on the waterfall design and pool performance , investor would use assumptions to project cashflow of pools ,then base on waterfall design, distribute these cashflow to bonds.  ~ to invest a MBS/ABS bonds
* Operation
> They would focus on regulatory reporting, asset tagging, ongoing deal monitoring. ~ to automate reporting/accounting process

While there are different trading/structuring/regulatory rules in each market, it is very hard to build an universal solution pertains to all the structured products. Clojucture would use namespace `local` to accommodate country specific/market specific/product specific rules .

* [China ABS](https://github.com/yellowbean/clojucture/wiki/%E4%B8%AD%E5%9B%BDABS---%E4%BA%A7%E5%93%81%E8%AE%BE%E8%AE%A1) (Working in progress)

all the namespaces except `clojucture.local` are collections of abstraction of foundation pieces fit into a real `Deal`
while `clojucture.local` has a real `classes`(`records` actually) ready to be initialized for analysis. 