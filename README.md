# Genie delivery connector

Integration documentation and an independent MCP acceptance client for
[Genie Delivery](https://github.com/Genie-Mobility/genie-delivery).

**Production.** The hosted MCP endpoint is `https://delivery.geniemobility.ai/mcp`
(stateless Streamable HTTP). Authentication is **OAuth** (PKCE S256, public client,
dynamic client registration). `initialize` and `tools/list` work without a token;
every `tools/call` requires an access token. Do not use a static bearer key.

Setup: [https://delivery.geniemobility.ai/docs/agent-setup](https://delivery.geniemobility.ai/docs/agent-setup).
Public discovery: [/llms.txt](https://delivery.geniemobility.ai/llms.txt),
[/.well-known/mcp](https://delivery.geniemobility.ai/.well-known/mcp).

Confirming a delivery can authorize a saved card and queue a real courier. Directory
reviewers use a dedicated test account that never charges a live card and is never
dispatched. The connector does not place restaurant orders.

## Muse availability

The intended product is Meta's Muse Connector Platform
([docs](https://platform.muse.ai/docs), [portal](https://platform.muse.ai/)).
Connect with the MCP URL above and OAuth DCR. Muse's Test step lists tools without
credentials. Official listing is a separate portal submission.

## Integration contract

Seven tools:

| Tool | Purpose | Side effects |
| --- | --- | --- |
| `check_availability` | Live courier snapshot | None (read-only) |
| `get_delivery_quote` | Price a San Francisco delivery | Persists an expiring quote |
| `reserve_delivery` | Hold capacity for a quote | Persists a 5-minute reservation |
| `confirm_delivery` | Book after the person approves | Authorizes the saved card; may queue a courier |
| `submit_pickup_details` | Restaurant-flow pickup confirmation | Moves a waiting delivery to queued |
| `get_delivery_status` | Inspect delivery and events | None (read-only) |
| `cancel_delivery` | Cancel before pickup | Voids the payment hold |

Every mutating tool requires `idempotency_key`; reuse the same key with identical
arguments after an ambiguous response. Query status before retrying an uncertain
confirmed action. Do not label a hold or quote as a confirmed delivery.

Request OAuth scopes `deliveries:read deliveries:write`. See
[agent setup](https://delivery.geniemobility.ai/docs/agent-setup) and
[listing docs](https://github.com/Genie-Mobility/genie-delivery/tree/main/docs/listing)
in `genie-delivery`.

This repository still ships a bounded JSON/finite-SSE acceptance client
(`scripts/mcp_demo.py`) that can send a bearer token. That is **not** the production
connect path. Production clients must complete OAuth. Never put keys in URLs,
committed files, screenshots, conversation prompts, or test output.

```sh
# Optional local harness only; production uses OAuth, not this token.
read -rsp 'Token: ' GENIE_SANDBOX_TOKEN; echo
export GENIE_SANDBOX_TOKEN
python3 scripts/mcp_demo.py --endpoint https://delivery.geniemobility.ai/mcp
unset GENIE_SANDBOX_TOKEN
```

## Sources

- [Agent setup](https://delivery.geniemobility.ai/docs/agent-setup)
- [Muse connector guidelines](https://platform.muse.ai/docs)
- [Muse Connector Platform](https://platform.muse.ai/)
- [Genie Delivery](https://github.com/Genie-Mobility/genie-delivery)
