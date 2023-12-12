# Structure of the API
From an API modelling point of view, a Matryoshka approach is chosen here. This is due to the fact that this API shall cover Credit Cards as well as Debit and Prepaid Cards.

Please note that the three-tiered approach does not reflect the three card types, but different use cases as described below.


![API Structure](https://github.com/swissfintechinnovations/ca-card/blob/4a1b6198464dbe7877092c3109ae6dcfb84548ba/Card-API.png)

## Level 1
Read only Card overview, read only PFM/BFM

## Level 2
Any Level 1 use case, plus expense management

## Level 3:
Any Level 2 use case, plus mapping and management of customer, organization and contract structures