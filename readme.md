# Westpay Agentic Skill

A documentation skill for AI coding agents building and reviewing Westpay payment integrations.

It provides reference-backed guidance for:

- Online API and Online API Sandbox
- Access API 2.0
- EPAS protocol and the EPAS Client Library (ECL)
- PAaS terminal applications
- SoftPOS Android App2App integrations

## Usage

Install or make this skill available to your AI coding assistant, then describe the integration task and name the Westpay product surface when known. For example:

```text
Use the Westpay Agentic Skill to create a TypeScript Online API client for
terminal linking and purchase requests. Target the demo environment and use
placeholders for credentials and terminal identifiers.
```

More ready-to-use prompts are available in [examples/prompts.md](examples/prompts.md).

## Reference guide

| Integration surface | Reference |
| --- | --- |
| Online API | [references/online-api.md](references/online-api.md) |
| Access API 2.0 | [references/access-api-2.md](references/access-api-2.md) |
| Online API Sandbox | [references/sandbox.md](references/sandbox.md) |
| EPAS protocol | [references/epas.md](references/epas.md) |
| EPAS Client Library | [references/ecl.md](references/ecl.md) |
| PAaS | [references/paas.md](references/paas.md) |
| SoftPOS | [references/softpos.md](references/softpos.md) |
| Production guardrails | [references/guardrails.md](references/guardrails.md) |

## Principles

- Load only the relevant reference material for the requested integration surface.
- Keep REST, Android App2App, direct EPAS, client-library, and terminal-app flows separate.
- Use placeholders for credentials and environment-specific identifiers.
- Follow the production guardrails for payment, refund, reversal, terminal-management, and credential-handling work.

See [SKILL.md](SKILL.md) for the complete agent instructions and workflow.
