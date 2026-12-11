Please **do not** modify the name of this page ('Roadmap'). SFTI's GitHub infrastructure automations for API versioning releases rely on the structre of this page and its name. For more details see [SFTI GitHub Actions](https://github.com/swissfintechinnovations/.github/wiki/Github-Actions).

---
## 2026
- v2.0.0 - 11. December 26: release Card API level 2


### Release v2.0.0 -- latest

Release of the standardized Card API [Level 2](https://github.com/swissfintechinnovations/ca-card/wiki/Card-API-Level-2). The review was done with [PR #43](https://github.com/swissfintechinnovations/ca-card/pull/43).  
New endpoints were added for read-only access to card accounts, persons, statements, card-account-bundles and card-contracts. The existing endpoints were modified to make the levels as compatible as possible.  
The new endpoints are:

- GET /card-accounts - Provides a list of card accounts which match the provided query parameters
- GET /card-accounts/{cardAccountId} - Provides a single card account which matches the id
- GET /persons - Provides a list of persons which match the provided query parameters
- GET /persons/{personId} - Provides a single person which matches the id
- GET /statements - Provides a list of statements which match the provided query parameters
- GET /statements/{statementId} - Provides a single statement which matches the id
- GET /statements/{statementId}/document - Provides a single statement which matches the id as pdf file
- GET /card-contracts - Provides a list of card contracts which match the provided query parameters
- GET /card-contracts/{cardContractId} - Provides a single card contract which matches the id
- GET /card-account-bundles - Provides a list of card account bundles which match the provided query parameters
- GET /card-account-bundles/{cardAccountBundleId} - Provides a single card account bundle which matches the id


---
## 2025
- v1.0.0 - 10. May 25 : initial release Card API level 1


### Release v1.0.0

First public version of the standardized Card API ([Level 1](https://github.com/swissfintechinnovations/ca-card/wiki/Card-API-Level-1), entities of the other levels will be part of a future release), including feedback from the review phase (see [PR #18](https://github.com/swissfintechinnovations/ca-card/pull/18)). Released endpoints with read-only access to transaction and card information for basic use cases:

- GET /cards – Provides a list of cards which match the provided query parameters
- GET /cards/{cardId} – Provides a single card which matches the cardId
- GET /card-tokens – Provides a list of card tokens which are associated with a card
- GET /card-tokens/{tokenId} – Provides a single token which matches the tokenId
- GET /card-transactions – Provides a list of transactions which match the provided query parameters
- GET /card-transactions/{transactionId} – Provides a single transaction which matches the transactionId


---