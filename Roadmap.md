Please **do not** modify the name of this page ('Roadmap'). SFTI's GitHub infrastructure automations for API versioning releases rely on the structre of this page and its name. For more details see [SFTI GitHub Actions](https://github.com/swissfintechinnovations/.github/wiki/Github-Actions).

---

## 2025
- v1.0.0 - 10. May 25 : initial release Card API level 1


### Release v1.0.0 -- latest

First public version of the standardized Card API ([Level 1](https://github.com/swissfintechinnovations/ca-card/wiki/Card-API-Level-1), entities of the other levels will be part of a future release), including feedback from the review phase (see [PR #18](https://github.com/swissfintechinnovations/ca-card/pull/18)). Released endpoints with read-only access to transaction and card information for basic use cases:

- GET /cards – Provides a list of cards which match the provided query parameters
- GET /cards/{cardId} – Provides a single card which matches the cardId
- GET /card-tokens – Provides a list of card tokens which are associated with a card
- GET /card-tokens/{tokenId} – Provides a single token which matches the tokenId
- GET /card-transactions – Provides a list of transactions which match the provided query parameters
- GET /card-transactions/{transactionId} – Provides a single transaction which matches the transactionId


---