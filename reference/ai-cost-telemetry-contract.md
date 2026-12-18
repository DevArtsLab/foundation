# AI cost telemetry contract

- Normative contract for ai-cost telemetry ports (LAB-ADR-0003, LAB-ADR-0004).
- Ports implement this document; they do not define it.

## Version

- `SCHEMA_VERSION = 1`.
- Bump on any change to tables, columns, or the deterministic-JSON rule.
- Each port writes `PRAGMA user_version = SCHEMA_VERSION` into its ledger; a port that opens a ledger with a higher `user_version` than it implements must refuse to write.

## Table: ai_calls

One row per provider call, plus one `cache_hit = 1` row per response-cache hit (zero cost, zero tokens).

| Column | Type | Null | Meaning |
| ------ | ---- | ---- | ------- |
| id | INTEGER PK | no | rowid |
| ts | TEXT | no | UTC ISO-8601 `strftime('%Y-%m-%dT%H:%M:%fZ','now')` |
| feature | TEXT | no | named product feature, e.g. `genui-spec` |
| customer | TEXT | yes | session/customer id when known |
| provider | TEXT | no | `anthropic`, `openai`, other slug |
| model | TEXT | no | provider model id as sent |
| input_tokens | INTEGER | yes | excludes cached tokens in both provider shapes |
| output_tokens | INTEGER | yes | completion tokens |
| cache_write_tokens | INTEGER | yes, default 0 | Anthropic cache_creation count; OpenAI 0 |
| cache_read_tokens | INTEGER | yes, default 0 | cached input tokens |
| cost_usd | REAL | yes | computed; null when model unpriced |
| cache_hit | INTEGER | no, default 0 | 1 = served from response_cache |
| latency_ms | INTEGER | yes | wall time of execute() |
| status | TEXT | no, default 'ok' | `ok` or `error` |
| error | TEXT | yes | first 500 chars of error message |

Index: `idx_calls_feature_ts (feature, ts)`.

## Table: response_cache

| Column | Type | Notes |
| ------ | ---- | ----- |
| key | TEXT PK | sha256 hex digest, see below |
| feature, provider, model | TEXT | provenance |
| body | TEXT | raw provider response, JSON-serialized |
| created_at | TEXT | UTC, default now |
| expires_at | TEXT | UTC, `created_at + ttl` |

## Cache-key digest

`sha256_hex(provider | "|" | model | "|" | deterministic_json(request_body))`

- Deterministic JSON: keys sorted, separators `,` and `:`, raw UTF-8 (no ASCII escaping), no whitespace.
- A top-level string body is hashed as-is.

## Usage normalization

- Anthropic `usage`: `input_tokens` (already excludes cached), `output_tokens`, `cache_creation_input_tokens`, `cache_read_input_tokens`.
- OpenAI `usage`: `input_tokens = prompt_tokens - cached_tokens`, `output_tokens = completion_tokens`, cached read from `prompt_tokens_details.cached_tokens`, cache_write 0.

## Conformance

- `tool-ai-costs/conformance/*.json` holds golden vectors (cache keys, usage extraction, cost).
- Every port's test suite must consume them.
