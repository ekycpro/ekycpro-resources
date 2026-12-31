# eKYC Pro prices and limits

[Official prices](https://ekycpro.com/pricing) · [API documentation](https://docs.ekycpro.com/) · [Funding and resumption](billing.md)

Use the public rates for requested estimates and internal planning. Prices are static and account terms may differ. Distinguish known upload restrictions from billing floors. For an explicit cap or price condition, verify that the entire requested operation fits, including any minimums. If unable to establish that, pause and explain once. For an uncapped, explicit execution request proceed at the configured account rate without requiring a quote, screenshot, currency conversion or separate payment confirmation. Never run a paid price probe.

## Rates and minimums

| Product | Published USD basis |
| --- | --- |
| [Single platform calls](https://ekycpro.com/per-call-api) | From $0.001 each. The general pricing page quotes $0.001–$0.015 per check. This is not a rate for every endpoint. |
| [Combo](https://ekycpro.com/combo-check-api) | Sum of selected regular service prices. Each determined service is billed separately. |
| [Phone Trust Score](https://ekycpro.com/unified-score-api) · `phone_score` | $0.10 per delivered score |
| [Email Trust Score](https://ekycpro.com/email-trust-score-api) · `email_score` | $0.05 per delivered score |

The two score pages give specific prices above the general range. Use the dedicated prices for estimates, never the general ceiling. No delivered score means no score charge. The public overview does not itemize every code in the [catalog](catalog.md). Verify individual rates for requested quotes or explicit cost limits. Do not infer rates from example responses. A single request has one identifier. Do not apply bulk minimums.

The [services endpoint](https://docs.ekycpro.com/services-api/) reports type, input and enabled status, not a price. The [balance response](https://docs.ekycpro.com/balance-api/) labels balance in credits. Confirm the conversion before comparing with USD. The published entry top-up is $19.90 with no monthly fee. Do not treat it as per-task spend.

## Trial

Ask support for free trial credit. Confirm the amount and eligible endpoints. The user signs up and contacts official support personally. Verify eligibility, expiry and applicable products before deducting any trial credit. An offer is not an available balance.
