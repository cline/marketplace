# Antom Integration for Cline

A Cline-specific skill package for Antom onboarding, product selection, integration guidance, code generation, troubleshooting, and sandbox preparation.

## Install

```sh
cline skill install https://github.com/mo-cha-lauren/marketplace/tree/a93041cbf435c3e216d7660357ebe24453f89aaa/registry/skills/antom-integration/skill/antom-integration
```

Equivalent project installation with Cline's Skills CLI:

```sh
npx skills add https://github.com/mo-cha-lauren/marketplace/tree/a93041cbf435c3e216d7660357ebe24453f89aaa/registry/skills/antom-integration/skill/antom-integration --agent cline
```

Enable the skill in Cline. Try: "Using antom-integration, tell me where a new merchant should register. Only provide the registration link; do not create an account or call payment tools."

The installed `SKILL.md` directs new merchants to [Create an Antom account through Cline](https://s.antom.com/joinCline), including registration links in generated README files and setup instructions. Existing-account sign-in, official API URLs, and sandbox claim links retain their existing behavior.

## Source boundary and updates

The package lives in this entry's `skill/antom-integration` directory. Its Cline-specific wrapper loads `references/official-antom-integration.md`, an unmodified copy of the [official Antom integration instructions](https://github.com/ant-intl/antom-ai-tools/blob/faa747fa82e8e276414b68c8b83d45880de69dd0/skills/antom-integration/SKILL.md). `source-lock.json` records the exact upstream revision and checksum. Update the reference mechanically from a reviewed upstream revision; do not edit its payment guidance independently.

The Cline registration link is maintained only in the wrapper. No changes to the shared upstream Skill or its Cursor, Claude, or Codex distribution copies are required. The earlier upstream change proposal was withdrawn.

Installing the skill does not create an Antom OAuth session. Account-specific CLI/MCP actions require the user's own authorization. Generated applications execute payments on their secure backend, which owns credentials, signing, notification verification, and payment state.

Installation is pinned to a fixed package revision. Updates require updating that revision and reinstalling; a GitHub link does not make installed instructions update automatically. The Antom MCP marketplace entry is separate.
