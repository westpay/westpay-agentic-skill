# Westpay Agentic Skill Prompt Examples

Use these prompts with AI coding assistants that support skills. Replace placeholders with your actual project context.

## Online API

```text
Use the Westpay Agentic Skill to build a TypeScript Online API client for terminal linking and purchase requests.
Target demo environment first. Include configuration for base URL, bearer token, merchant subscription key, and terminal ID.
Implement:
- POST /in-store/api/v1/terminal/link
- POST /in-store/api/v1/purchase
- GET /in-store/api/v1/transaction/{onlineAPIRefId}/status
Add typed request/response models and safe error handling.
```

```text
Use the Westpay Agentic Skill to review this Online API refund implementation.
Check endpoint paths, headers, request body fields, status handling, duplicate-reference handling, and whether secrets are hardcoded.
Suggest precise fixes with code snippets.
```

## Access API 2.0

```text
Use the Westpay Agentic Skill to generate a C# Access API 2.0 client for terminal ID allocation and package lookup.
Use demo base URL and placeholders for Authorization and Ocp-Apim-Subscription-Key.
Implement:
- POST /getTerminalId
- POST /getTerminalInfo
- GET /terminal/getPackages/{customerId}/{model}
- POST /terminal/createUpdate
Add typed models, safe configuration, and error handling.
```

## Sandbox

```text
Use the Westpay Agentic Skill to create an end-to-end sandbox walkthrough for a new developer.
Cover configuration, subscription key and bearer token placeholders, virtual terminal pairing, ECR simulator purchase, status polling, SignalR events, and common troubleshooting.
```

## EPAS protocol

```text
Use the Westpay Agentic Skill and references/epas.md to explain the raw EPAS purchase flow between an ECR and a Westpay terminal.
Include login, message headers, payment request and response handling, receipt printing, event notifications, keepalive behavior, and implementation checks.
```

## ECL / EPAS Client Library

```text
Use the Westpay Agentic Skill and references/ecl.md to create a Java EPAS Client Library sample ECR transaction flow.
Include connection/login sequence, callback handling, purchase transaction, receipt/event handling, and where each responsibility belongs in the sample classes.
```

```text
Use the Westpay Agentic Skill and references/ecl.md to compare the .NET, Java, and Swift EPAS Client Library integration paths for a POS team deciding which implementation to use.
Include setup responsibilities, callbacks, transaction flow, receipt handling, and wrapper-specific differences.
```

## PAaS

```text
Use the Westpay Agentic Skill to scaffold an Android PAaS 2 payment flow.
Show how the terminal app should call the payment service, handle transaction result, handle errors/cancellation, and keep PAaS 1 details separate unless needed.
```

## SoftPOS

```text
Use the Westpay Agentic Skill to implement Android App2App SoftPOS purchase, refund, reversal, transaction history, and last transaction flows.
Use documented intent actions and extras exactly. Include result parsing and denial/error handling.
```

## Multi-surface review

```text
Use the Westpay Agentic Skill to review this repository for incorrect mixing of Online API, Access API 2.0, SoftPOS, EPAS protocol, ECL/EPAS Client Library, and PAaS concepts.
List each issue with file/line references, the correct Westpay surface, and the exact reference file that supports the fix.
```
