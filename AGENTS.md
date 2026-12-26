# AGENTS.md

Unofficial, independently maintained machine-readable specifications for **SSI FastConnect API** (currently **`3.3.2`**). Not affiliated with SSI; SSI does not publicly host raw OpenAPI/AsyncAPI files.

Authoritative source: <https://developers.ssi.com.vn/docs/api-reference>

## Repository layout

- `api.yaml` — OpenAPI 3.1.0 spec for the REST API (`https://api.ssi.com.vn`, `/api/v3/*`).
- `asyncapi.yaml` — AsyncAPI 3.0.0 spec for WebSockets:
  - `wss://stream.ssi.com.vn` (`TRADING` and `DATA` streams, heartbeat).
  - `wss://api.ssi.com.vn/ws/v3/trading` (request/response trading API; requires `tradingws:*:*` scopes).
- `docs/error-code.md` — `ErrCode` catalog (includes Corporate Actions and Batch Order validation codes).
- `docs/fco-ref.md` — Conditional order (FCO) types, parameters, and operators.
- `docs/order-stt-flow.md` — Order status codes, transitions, and Mermaid state diagram.
- `README.md` — Repo overview, versions, endpoint/method summary, and CLI usage.

## Editing conventions

- **No emojis** in spec or doc files.
- **Keep `description` fields concise.** Avoid long paragraphs, inline sample dumps, or over-summarizing behavior. Link to the official docs using `Xem thêm: [Tài liệu SSI Developer Portal](https://developers.ssi.com.vn/docs/api-reference)` (or the relevant appendix URL, e.g., `/appendix/error-codes`, `/appendix/fco-reference`).
- **Languages:** Keep `api.yaml` and `asyncapi.yaml` descriptions in Vietnamese; keep `docs/*.md` and `README.md` in English.
- **Never claim this repo is official.** Keep disclaimers accurate when editing `README.md`.
- **Keep versions aligned** across `api.yaml` (`info.version`), `asyncapi.yaml` (`info.version`), and `README.md` (unless the user explicitly scopes an update to one file).
- Preserve YAML style (2-space indentation, double-quoted strings for descriptions) and reuse `$ref` pointers in `asyncapi.yaml` (`operations` -> `channels/*/messages` -> `components/messages` -> `components/schemas`).

## Common task: syncing a new API version

1. Check `https://developers.ssi.com.vn/` for version/changelog updates, new REST endpoints, new WebSocket methods/scopes, and new error/status codes.
2. Update `api.yaml` (paths, schemas, `info.version`).
3. Update `asyncapi.yaml` (server/channel descriptions, operations, `components/messages`, `components/schemas`, `info.version`).
4. Update `docs/` (`error-code.md`, `fco-ref.md`, `order-stt-flow.md`) if codes or types changed.
5. Update `README.md` versions, endpoint/method lists, and disclaimers.

## Validation

Quick local validation (Python `pyyaml` is available):

```powershell
python -c "import yaml; d = yaml.safe_load(open('api.yaml', encoding='utf-8')); print(d['info']['version'], len(d['paths']))"
python -c "import yaml; d = yaml.safe_load(open('asyncapi.yaml', encoding='utf-8')); print(d['info']['version'])"
```

When modifying `$ref`s in `asyncapi.yaml`, verify all internal `#/...` references resolve. Official CLI linters (optional):

```powershell
npx @redocly/cli lint api.yaml
npx @asyncapi/cli validate asyncapi.yaml
```
