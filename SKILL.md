---
name: westpay-agentic-skill
description: Westpay integration guidance for AI coding agents. Use when implementing, debugging, documenting, or reviewing Westpay Access API 2.0, Online API, Online API Sandbox, EPAS protocol, ECL/EPAS Client Library, PAaS terminal apps, or SoftPOS Android App2App integrations; when generating code snippets, API clients, request/response models, transaction flows, terminal onboarding, payment/refund/reversal/reporting logic, or production-readiness guardrails for Westpay payment integrations.
---

# Westpay Agentic Skill

Use this skill to produce accurate Westpay integration code and guidance. Before answering implementation questions, identify the integration surface and load the smallest relevant reference file.

## Reference selection

- **Online API**: read `references/online-api.md` for REST endpoints under `/in-store/api/v1`, terminal link/unlink, purchase, retrieve/cancel/refund/reverse, print receipt, metadata, reporting, features, FAQ, and Online API errors.
- **Access API 2.0**: read `references/access-api-2.md` for `/access/v2` terminal ID handling, terminal information, package lookup, and terminal create/update.
- **Sandbox**: read `references/sandbox.md` for Online API sandbox setup, ECR simulator, virtual terminal simulator, SignalR behavior, and end-to-end sandbox walkthroughs.
- **EPAS protocol**: read `references/epas.md` for raw EPAS XML Sale-to-POI terminal message behavior.
- **ECL / EPAS Client Library**: read `references/ecl.md` for EPAS Client Library integrations in .NET, Java, and Swift, including callbacks, connection/login, transactions, receipts/events, function references, models, enums, wrapper parity, operating parameters, downloads, and sample ECR classes.
- **PAaS**: read `references/paas.md` for Android apps running on Westpay terminals, PAaS 2 library usage, transaction handling, and PAaS 1 legacy library guidance.
- **SoftPOS**: read `references/softpos.md` for Android App2App intent actions, extras, result handling, reporting, and SoftPOS errors.
- **Safety and review**: read `references/guardrails.md` before generating production-facing code, credential handling, payment/refund/reversal logic, terminal update logic, or integration reviews.
- **Prompt patterns**: read `examples/prompts.md` when the user asks how to prompt an AI coding tool or wants starter prompts.

## Core workflow

1. Classify the request by product surface: Online API, Access API 2.0, Sandbox, EPAS protocol, ECL/EPAS Client Library, PAaS, or SoftPOS.
2. Load the relevant reference file and `references/guardrails.md` for implementation or review work.
3. Preserve endpoint paths, HTTP methods, Android intent actions, header names, request fields, response fields, callback names, enum values, and status/error handling exactly as documented.
4. Use placeholders for secrets and environment-specific identifiers: `<access-token>`, `<merchant-subscription-key>`, `<terminal-id>`, `<customer-id>`, `<store-id>`, `<ecr-id>`, `<registration-code>`, `<online-api-ref-id>`.
5. Prefer documented demo or sandbox environments in examples unless the user explicitly asks for production.
6. Do not mix integration surfaces. Online API and Access API 2.0 use REST. SoftPOS uses Android intents. EPAS protocol uses XML Sale-to-POI terminal messages. ECL/EPAS Client Library wraps terminal communication for .NET, Java, and Swift. PAaS runs Android apps on Westpay terminals.
7. When details are not in the loaded public reference, say what is missing and ask for the missing contract instead of inventing behavior.
8. For code generation, include minimal runnable code, explicit configuration points, and error handling for documented response/status/error cases.

## Common Westpay integration map

- Access API 2.0: terminal ID allocation and terminal/package management.
- Online API: terminal onboarding, payment requests, refunds, reversals, cancel, status retrieval, receipt printing, metadata, features, and reporting.
- Online API Sandbox: safe test environment with browser ECR simulator, virtual terminal simulator, and SignalR transaction events.
- EPAS protocol: direct XML Sale-to-POI integration between ECR/POS systems and Westpay terminals.
- ECL / EPAS Client Library: .NET, Java, and Swift wrapper integrations that manage terminal connectivity, callbacks, transactions, receipts, and events.
- PAaS: Android applications on Westpay terminals using PAaS libraries and payment application services.
- SoftPOS: Android App2App integration with the Westpay SoftPOS application.

## Output standards

- Include exact endpoint, action, callback, field, enum, or class names in generated code and explanations.
- Include required REST headers for REST examples: `Authorization: Bearer <access-token>` and `Ocp-Apim-Subscription-Key: <merchant-subscription-key>`.
- Include `Content-Type: application/json` for JSON request bodies.
- Treat payment amounts, currency codes, terminal IDs, transaction references, merchant identifiers, registration codes, and environment-specific values as user/configuration data.
- Never hardcode credentials, subscription keys, bearer tokens, merchant IDs, terminal IDs, production URLs, or registration codes into generated source.
- For sensitive operations such as refund, reversal, unlink, cancel, or terminal update, include confirmation, idempotency/reference handling, and clear error handling where the app context allows it.
