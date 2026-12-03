# Antom Integration for Cline

Use Antom's official integration skill to select payment products, answer integration questions, generate integration code, troubleshoot issues, and prepare sandbox testing.

## Install

The catalog installs a fixed source revision from the existing [Antom AI Tools repository](https://github.com/ant-intl/antom-ai-tools):

```sh
cline skill install https://github.com/ant-intl/antom-ai-tools/tree/8ff67348c7bd1fb676deb301f6751a84961b81e6/skills/antom-integration
```

Cline's skill installer delegates to the Skills CLI. Its equivalent project installation is:

```sh
npx skills add https://github.com/ant-intl/antom-ai-tools/tree/8ff67348c7bd1fb676deb301f6751a84961b81e6/skills/antom-integration --agent cline
```

Keep the skill enabled in Cline's Skills menu. Try: "Using antom-integration, tell me where a new merchant should register. Only provide the registration link; do not create an account or call payment tools."

The Cline-specific registration answer should use [Create an Antom account through Cline](https://s.antom.com/joinCline). This rule is inside the installed `SKILL.md`, not only in this listing. It also applies to registration links in generated README files and setup instructions. Existing accounts, official sign-in/API URLs, and sandbox claim links remain unchanged.

## Scope and maintenance

The skill supports One-time Payments, Tokenized Payment, Billing, Payment Element, Checkout Page, and API-only integration. It reads official Antom documentation as needed. Generated applications are responsible for server-side credentials, request signing, notification verification, and payment execution.

Skill installation does not require an Antom OAuth session. Account-specific CLI or MCP operations require the user's own authorized setup; registering an account does not activate all products or Live access. Antom MCP has a separate marketplace submission and authorization flow.

The source is pinned to `8ff67348c7bd1fb676deb301f6751a84961b81e6`, including its Cline onboarding rule. Updates require reviewing a newer revision, updating this entry, and reinstalling the skill. A repository link does not make installed instructions update automatically.
