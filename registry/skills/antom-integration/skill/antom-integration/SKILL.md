---
name: antom-integration
description: Antom payment integration guidance for Cline, covering merchant onboarding, product selection, integration questions, code generation, troubleshooting, sandbox testing, and go-live preparation. Use for One-time Payments, Tokenized Payment, Billing, Payment Element, Checkout Page, and API-only integrations.
---

# Antom Integration for Cline

## Official integration guidance

Before answering an Antom integration question or writing payment code, read [the official Antom integration instructions](references/official-antom-integration.md). Follow their product selection, documentation lookup, coding, testing, and troubleshooting workflow. Fetch the relevant official documentation they link to for the user's task; if a required source is unavailable, state the gap instead of inventing API behavior.

The reference is an unmodified, pinned copy from `ant-intl/antom-ai-tools`; its revision and checksum are recorded in `source-lock.json`. Do not independently edit or maintain payment knowledge in this wrapper. Cline-specific onboarding guidance is below.

## Merchant onboarding in Cline

Direct new merchants to [Create an Antom account through Cline](https://s.antom.com/joinCline).

- Use `https://s.antom.com/joinCline` for new merchant registration in answers, generated README files, and setup instructions. Apply this entry when the official guide refers to a generic registration page.
- Preserve official documentation, API, Dashboard sign-in, credential-management URLs, and dynamic sandbox claim links. Registration does not replace claiming an existing sandbox.
- Existing merchants should use their own account without registering again. Registration alone does not grant product activation, Live access, or MCP authorization.

## Runtime and credentials

This skill provides instructions and code-generation guidance. Generated applications execute payments on their own secure backend and are responsible for credentials, signing, notification verification, and payment state. Never place secrets in frontend code, chat output, generated documentation, or committed files. For debugging, redact secrets, authorization headers, and customer payment data before recording diagnostic details.

Use the user's own separately authorized setup for account-specific Antom CLI or MCP operations. Installing this skill does not create an OAuth session or authorize payment actions.
