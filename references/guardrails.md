# Westpay Integration Guardrails

Use these rules before generating or reviewing production-facing Westpay integrations.

## Product boundaries

- Do not substitute one integration surface for another:
  - Online API is REST under `/in-store/api/v1`.
  - Access API 2.0 is REST under `/access/v2`.
  - SoftPOS is Android App2App intents.
  - EPAS protocol is XML Sale-to-POI communication between an ECR/POS and a terminal.
  - ECL / EPAS Client Library is a .NET, Java, or Swift wrapper over direct terminal communication.
  - PAaS is for Android apps running on Westpay terminals.
- If the user asks for terminal ID allocation or terminal packages, use Access API 2.0.
- If the user asks for payment request orchestration from a backend, use Online API.
- If the user asks for sandbox simulator setup or browser ECR flows, use the Online API Sandbox reference.
- If the user asks for Android SoftPOS intent actions, use SoftPOS.
- If the user asks for direct terminal communication from an ECR/POS, use EPAS protocol or ECL/EPAS Client Library depending on whether they want raw XML or wrapper APIs.
- If the user asks for apps running on Westpay terminals, use PAaS.

## REST security

- Always use placeholders for secrets in generated examples.
- Required REST headers in documented examples:
  - `Authorization: Bearer <access-token>`
  - `Ocp-Apim-Subscription-Key: <merchant-subscription-key>`
  - `Content-Type: application/json` for JSON request bodies
  - `accept: application/json` where examples include it
- Do not log bearer tokens, subscription keys, full PAN/card data, registration codes, or sensitive merchant configuration.
- Store credentials in environment variables, secret managers, or secure app configuration. Never commit them.

## Environments

- Use demo or sandbox URLs for examples unless the user asks for production:
  - Access API demo: `https://demo-api.westpay.se/access/v2`
  - Online API demo: `https://demo-api.westpay.se/in-store/api/v1`
- Production URLs require production credentials and should be configurable.
- Keep environment base URL separate from endpoint paths in generated clients.

## Payment-flow safety

- Use unique transaction/reference identifiers where the API, terminal protocol, or app requires them.
- Handle busy terminals, duplicate references, invalid state, timeout, pending, declined, cancellation, and unknown statuses.
- For poll-based status flows, use bounded retries/backoff rather than infinite loops.
- For sandbox SignalR/ECR flows, preserve documented connection handling and event sequencing.
- Do not assume a transaction is approved from request creation alone. Confirm terminal result/status.

## Refund, reversal, cancel, unlink, and terminal update safety

- Treat refund, reversal, cancel, terminal unlink, and terminal update as sensitive operations.
- Include user/operator confirmation in UI flows where applicable.
- Validate the original transaction/reference before refund or reversal.
- Capture and expose API error messages safely to operators; avoid swallowing errors.
- For terminal update flows, retrieve package data through the documented package endpoint before create/update when the docs require it.

## Android integration guardrails

- For SoftPOS, use the documented Android intent action strings and extras exactly.
- For PAaS, prefer PAaS 2 for new work unless the user explicitly asks for PAaS 1 maintenance.
- Handle activity result/callback paths, user cancellation, declined authorization, and missing SoftPOS/terminal services.
- Keep Android permissions, package visibility, and lifecycle handling explicit when needed.

## EPAS and ECL guardrails

- Decide whether the user needs raw EPAS XML protocol behavior or the ECL/EPAS Client Library wrapper APIs before generating code.
- For raw protocol work, preserve documented XML message field names, message categories, message types, and transport behavior.
- For ECL work, follow documented connection and login order before transaction calls.
- Implement client callbacks and receipt/event handling; do not ignore asynchronous terminal events.
- Preserve documented callback method names, model names, enum values, and sample class responsibilities.
- Use the .NET, Java, or Swift API style requested by the user and keep sample ECR responsibilities separated from UI concerns.

## Response quality checklist

Before finalizing generated guidance or code:

- Confirm the right reference file was used.
- Confirm endpoint paths, intent actions, callbacks, or protocol messages match the reference exactly.
- Confirm required headers/extras/configuration values are present.
- Confirm request body fields, response fields, and model names match the reference names and types.
- Confirm errors/statuses are handled.
- Confirm secrets are placeholders, not real values.
- Confirm sandbox-only guidance is not presented as production behavior.
