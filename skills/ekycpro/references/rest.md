# eKYC Pro REST

[Official guidance](https://docs.ekycpro.com/). Origin `https://api.ekycpro.com`. Use `X-API-Key:` and the private variable in [setup](setup.md). Recheck the current account and [authorization](planning.md) before live use. This is a fixed reference. Do not guess unsupported parameters, status fields or rates.

Use Bash with curl 7.76+ in a new private directory per operation. The following helper takes only the listed paths and trusted options shown below. Never pass options from input data. No redirects, verbose tracing or automatic retries. Execute only the authorized operation, never all examples together.

```bash
set +x
umask 077
request() {
  local path="$1"
  shift
  [[ "$path" =~ ^(balance|services|check|check/combo/phone|check/combo/email)$ ]] || return 2
  [[ -n "${EKYCPRO_API_KEY:-}" && "$EKYCPRO_API_KEY" != *$'\n'* && "$EKYCPRO_API_KEY" != *$'\r'* ]] || return 2
  printf 'X-API-Key: %s\n' "$EKYCPRO_API_KEY" |
    curl -q --silent --show-error --fail-with-body --connect-timeout 15 --max-time 360 --header @- \
      "https://api.ekycpro.com/v1/$path" "$@"
}
```

Read-only verification uses `request balance > account.json`. Check HTTP status and documented success fields before relying on any amount. Keep receipts private even on errors. For JSON use a serializer, never interpolate untrusted text in shell commands. The examples use fictional data. IDs in paths must come from the matching account's job receipt.

## One identifier per request

Inspect `request services > services.json` for enabled types and inputs. This directory does not verify price. For the balance call read `balance` in credits. For `phone_score` and `email_score` consult their [specific rates](pricing.md). For a single check use `request check -H 'Content-Type: application/json' --data-binary @request.json > receipt.json` with this shape:

```json
{"service_type":"ws_business","identifier":"+12025550101"}
```

For a score use the single endpoint with `service_type` set to `phone_score` or `email_score` and a matching identifier. A missing score must not become zero. For a [combo](https://docs.ekycpro.com/combo-check/) choose `check/combo/phone` or `check/combo/email`. Example for phone:

```json
{"identifier":"+12025550101","service_types":["ws","telegram"]}
```

```bash
(set -C; request check/combo/phone -H 'Content-Type: application/json' --data-binary @combo.json > receipt.json)
```

Require HTTP success and check `success`. Preserve the selected service with `data.id` and the returned billing fields. Interpret `data.results` by service type. A null result with NOT_FOUND is unresolved. Preserve successful siblings. In combo responses reconcile `data.results` by service key and `data.total_cost_usd` against per-service `cost_usd`. Do not add the total twice. The account must cover the full combo before it runs. Stop on HTTP 402. Do not retry the whole combo. Historical records cannot establish current absence. Username activity accepts a handle or t.me link. Activity range lower bounds are not exact dates.

No file-task API is needed. Process each synchronous response once. On uncertain outcomes, stop and reconcile rather than repeating a paid call. Build and verify the requested files locally, then [deliver results and charges](../SKILL.md#deliver-results-and-charges).
