# Structure of the API

The specification of the Card API is structured in three different maturity levels, i.e. from an API modelling point of view, a Matryoshka approach is chosen here. This ensures that different users of the API with different availabilities of information still follow as similar an approach as possible, as well as to the aim that this API shall cover Credit Cards as well as Debit and Prepaid Cards. Parties negotiate among themselves which level of the API should be used; ideally, level 3, the most comprehensive level of the API, is aimed for, as this ensures maximum compatibility.

The levels build on each other. This means that level 1 supports the least functionality, but also requires the least information for use. Level 3 offers broader functionality with additional endpoints, but must also be used with complete data on the person/card/account. As the levels build on each other, it is also possible to communicate to lower levels via a proxy that filters the corresponding fields. For example, a data provider can have implemented level 3, but the proxy or end user can only map level 1 information and still receive corresponding responses for level 1.



Please note that the three-tiered approach does not reflect the three card types, but different use cases as described below.

![API Structure](https://github.com/swissfintechinnovations/ca-card/blob/4a1b6198464dbe7877092c3109ae6dcfb84548ba/Card-API.png)

## Level 1
Read only Card overview, read only PFM/BFM

## Level 2
Any Level 1 use case, plus expense management

## Level 3:
Any Level 2 use case, plus mapping and management of customer, organization and contract structures