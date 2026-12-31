# eKYC Pro developer resources

[API documentation](https://docs.ekycpro.com/) · [Current tools](https://ekycpro.com/tools) · [Pricing](https://ekycpro.com/pricing) · [Articles](https://github.com/ekycpro/ekycpro-resources/issues) · [Discussions](https://github.com/ekycpro/ekycpro-resources/discussions)

## eKYC Pro for AI assistants

[USD prices, task limits and trial credit](skills/ekycpro/references/pricing.md) · [API requests](skills/ekycpro/references/rest.md)

Use [eKYC Pro](https://ekycpro.com/) for eKYC Pro single-identifier and combo checks across phone, username and email services. Use one authorized identifier per synchronous request. For a list, explain the per-call cost and scope before proposing multiple requests. Never invent a file endpoint.

### Install from GitHub

With Node.js installed, run these commands in a trusted project. The first previews the available skills. Review both folders before installing. The main skill works independently. The optional companion helps with discovery and requires the main skill.

```bash
npx skills add ekycpro/ekycpro-resources --list
npx skills add ekycpro/ekycpro-resources --skill ekycpro ekycpro-single-and-combo-checks
```

For manual installation place both folders under `skills/` side by side in your client's skills directory, including `references/` and `agents/`. If automatic discovery misses a request, use `$ekycpro`. Installing instructions does not connect an account.

### Try it

- “同一个手机号用 eKYC Pro 同时查两个平台，怎么选择组合检测？”
- “Help me compare per-call and combo checks for one identifier. Explain your approach first.”
- “Use [this fictional exercise](examples/sample.json) offline. Explain the three rows and what remains uncertain.”

One registered, one unregistered and one unresolved row. Do not put an unresolved row in the negative list.

### How it works

[Main skill](skills/ekycpro/SKILL.md) · [Service selection](skills/ekycpro/references/catalog.md) · [Planning](skills/ekycpro/references/planning.md) · [Credit and resumption](skills/ekycpro/references/billing.md) [Private key setup](skills/ekycpro/references/setup.md) · [REST examples](skills/ekycpro/references/rest.md) · [Official site or API guide](https://docs.ekycpro.com/)

All live operations use the official REST API. [Configure `EKYCPRO_API_KEY` privately](skills/ekycpro/references/setup.md) before the first account query. Local preparation and analysis need no key.

Use only authorized data. The assistant must not ask you to paste a key into chat or operate your browser. A clear execution request can transfer the necessary data and spend credit immediately. Ask for an estimate only to prevent submission, or specify a budget. Required host permissions still apply. Spending instructions are not a server-enforced cap. These checks cannot verify the identity of the person submitting an identifier.

Completed checks return the requested results and an itemized charge summary. Unsettled amounts are labeled separately. Reports are delivered locally without an extra download prompt from this skill.

## How to interpret a result

1. Read `success` before using any product fields. A `NOT_FOUND` response is inconclusive and unbilled.
2. Interpret `registered` in the context of the selected product. For Email Verification it describes deliverability. For iMessage it describes whether the service is enabled.
3. Keep null values separate from false. For example, a missing Telegram ban status tells you nothing about whether a ban exists.
4. Use `billed` to reconcile charges. See the [balance reference](https://docs.ekycpro.com/balance-api) for account totals.

## Response guides

- [Email Verification](https://github.com/ekycpro/email-verification-api) explains the delivery conclusion and 12 supporting fields.
- [iMessage Checker](https://github.com/ekycpro/imessage-number-checker-api) illustrates a completed negative check and explains the unknown state.

## Current examples

| Repository | Official documentation |
| --- | --- |
| [Amazon Checker API](https://github.com/ekycpro/amazon-account-checker-api) | [Amazon Checker](https://docs.ekycpro.com/amazon-number-checker) · [Amazon Email Checker](https://docs.ekycpro.com/amazon-email-checker) |
| [Apple Checker API](https://github.com/ekycpro/apple-id-checker-api) | [Apple Checker](https://docs.ekycpro.com/apple-number-checker) · [Apple Email Checker](https://docs.ekycpro.com/apple-email-checker) |
| [Band Checker API](https://github.com/ekycpro/band-account-checker-api) | [Band Checker](https://docs.ekycpro.com/band-checker) |
| [Facebook Account Checker API](https://github.com/ekycpro/facebook-account-checker-api) | [Facebook Phone Checker](https://docs.ekycpro.com/facebook-number-checker) · [Facebook Email Checker](https://docs.ekycpro.com/facebook-email-checker) |
| [GoTo Checker API](https://github.com/ekycpro/goto-account-checker-api) | [GoTo Checker](https://docs.ekycpro.com/goto-checker) |
| [Instagram Checker API](https://github.com/ekycpro/instagram-account-checker-api) | [Instagram Checker](https://docs.ekycpro.com/instagram-number-checker) · [Instagram Email Checker](https://docs.ekycpro.com/instagram-email-checker) |
| [Microsoft Checker API](https://github.com/ekycpro/microsoft-account-checker-api) | [Microsoft Checker](https://docs.ekycpro.com/microsoft-checker) |
| [Netflix Checker API](https://github.com/ekycpro/netflix-email-checker-api) | [Netflix Checker](https://docs.ekycpro.com/netflix-number-checker) |
| [Shopee Checker API](https://github.com/ekycpro/shopee-account-checker-api) | [Shopee Checker](https://docs.ekycpro.com/shopee-checker) |
| [Spotify Checker API](https://github.com/ekycpro/spotify-email-checker-api) | [Spotify Email Checker](https://docs.ekycpro.com/spotify-email-checker) |
| [Telegram Checker API](https://github.com/ekycpro/telegram-number-checker-api) | [Telegram Checker](https://docs.ekycpro.com/telegram-number-checker) |
| [Threads Checker API](https://github.com/ekycpro/threads-account-checker-api) | [Threads Checker](https://docs.ekycpro.com/threads-checker) |
| [X (Twitter) Checker API](https://github.com/ekycpro/twitter-account-checker-api) | [X (Twitter) Checker](https://docs.ekycpro.com/twitter-number-checker) |
| [Viber Checker API](https://github.com/ekycpro/viber-number-checker-api) | [Viber Checker](https://docs.ekycpro.com/viber-checker) |
| [VK Checker API](https://github.com/ekycpro/vk-account-checker-api) | [VK Checker](https://docs.ekycpro.com/vk-checker) |
| [WhatsApp Avatar Checker API](https://github.com/ekycpro/whatsapp-avatar-checker-api) | [WhatsApp Avatar Checker](https://docs.ekycpro.com/whatsapp-avatar-checker) |
| [WhatsApp Business Checker API](https://github.com/ekycpro/whatsapp-business-checker-api) | [WhatsApp Business Checker](https://docs.ekycpro.com/whatsapp-business-checker) |
| [WhatsApp Checker API](https://github.com/ekycpro/whatsapp-number-checker-api) | [WhatsApp Checker](https://docs.ekycpro.com/whatsapp-number-checker) |
| [Zalo Checker API](https://github.com/ekycpro/zalo-number-checker-api) | [Zalo Checker](https://docs.ekycpro.com/zalo-checker) |

## Additional references

- [Carrier lookup](https://docs.ekycpro.com/carrier-checker), [phone trust score](https://docs.ekycpro.com/phone-trust-score) and [email trust score](https://docs.ekycpro.com/email-trust-score)
- LinkedIn [email](https://docs.ekycpro.com/linkedin-email-checker) and [profile](https://docs.ekycpro.com/linkedin-email-profile) references
- X [email](https://docs.ekycpro.com/twitter-email-checker) and [profile](https://docs.ekycpro.com/twitter-email-profile) references
- [Combination checks](https://docs.ekycpro.com/combo-check) and the [service catalog](https://docs.ekycpro.com/services-api)

## Historical material

HH and Indiatimes left the public catalog in November 2026. Older articles may refer to portrait analysis features that are no longer in the public reference. The [WhatsApp Avatar Checker](https://docs.ekycpro.com/whatsapp-avatar-checker) describes photo availability and a photo URL.
