---
name: engineering-standards
description: Authoritative pointer to Dotfusion's engineering standards. Use before writing or changing application code, before opening a pull request, when adding or changing environment variables, when editing CI/CD or deployment config, when wiring observability, when recording an architecture decision, when changing UI (accessibility), when adding a dependency, or when a developer asks "what's our standard for X", "check this against our rules", or "is this the Dotfusion way". Lists every engineering standard, where to find it, and the non-negotiable rules that apply to every change.
---

# Engineering standards

This skill is the single entry point to Dotfusion's engineering standards. It does not duplicate the standards. It tells you which document applies to the task in front of you and states the rules you must never violate.

The canonical source is [`Dotfusion/engineering-docs`](https://github.com/Dotfusion/engineering-docs). Read the governing document before acting on a topic, then return here for the next one. Read it from disk, per "Where to read the handbook" below.

## How to use this skill

1. Identify the task type (new code, refactor, dependency change, env change, CI change, UI change, infrastructure change, decision, doc change).
2. Open the standards row below that matches the task.
3. Read that document, resolving its path with the order in "Where to read the handbook", and apply its rules.
4. Confirm the non-negotiable rules are not violated.
5. If a decision is not covered, ask the developer. Do not invent defaults.

## Where to read the handbook

Every path in the table below is relative to the root of `engineering-docs`. Resolve it in this order and stop at the first one that works. Do not fetch a URL for a file you already have.

1. **The working directory**, when it is a checkout of this repository. Confirm it by the presence of `.claude-plugin/marketplace.json` at the root rather than by a folder name, since a client project can also contain a `security/` folder.
2. **The installed plugin**, at `${CLAUDE_PLUGIN_ROOT}/<path>`. The plugin is this whole repository, not only `ai/skills`, so every handbook document is on the developer's machine and tracks `main` wherever auto-update is on.
3. **The network**, only when neither of the above resolves: `https://raw.githubusercontent.com/Dotfusion/engineering-docs/main/<path>`.

Two things this buys, beyond speed. Answers keep working with no network, which matters behind a client VPN. And the handbook becomes searchable: a grep across the local copy answers "where does the handbook say X" with a file and a line, which is the correct way to answer a question that does not map onto one row of the table.

The GitHub links in the table are for a human reading this skill on GitHub, and for tier three. They are not the first place to look.

## Standards index

| Topic | Apply when | Document |
| --- | --- | --- |
| Engineering principles | At any technical decision point | [engineering-principles.md](https://github.com/Dotfusion/engineering-docs/blob/main/engineering/engineering-principles.md) |
| Code standards | Writing or refactoring code, naming, comments, error handling, dependency hygiene | [code-standards.md](https://github.com/Dotfusion/engineering-docs/blob/main/development/code-standards.md) |
| Development workflow | Creating a branch, opening a pull request, doing code review | [development-workflow.md](https://github.com/Dotfusion/engineering-docs/blob/main/development/development-workflow.md) |
| Architecture Decision Records | Choosing a framework, library, or pattern; deviating from a standard | [architecture-decision-records.md](https://github.com/Dotfusion/engineering-docs/blob/main/engineering/architecture-decision-records.md) |
| Testing strategy | Deciding what to test and at what level | [testing-strategy.md](https://github.com/Dotfusion/engineering-docs/blob/main/quality/testing-strategy.md) |
| Testing types | Picking unit, integration, component, E2E, or other | [testing-types.md](https://github.com/Dotfusion/engineering-docs/blob/main/quality/testing/testing-types.md) |
| Performance | Adding a dependency, an image, a font, or a third-party script; any Core Web Vitals regression | [performance.md](https://github.com/Dotfusion/engineering-docs/blob/main/quality/performance.md) |
| E2E testing | Writing or configuring Playwright tests | [e2e-testing.md](https://github.com/Dotfusion/engineering-docs/blob/main/quality/testing/e2e-testing.md) (see also `playwright-best-practices` and `playwright-cli` skills) |
| CI/CD | Editing workflow files, branch protection, deploy triggers, rollback | [ci-cd.md](https://github.com/Dotfusion/engineering-docs/blob/main/delivery/ci-cd.md) |
| Observability | Wiring error tracking, logs, uptime, alerts | [monitoring.md](https://github.com/Dotfusion/engineering-docs/blob/main/observability/monitoring.md) |
| Incident response | A live system is broken or degraded, or a secret may be exposed | [incident-response.md](https://github.com/Dotfusion/engineering-docs/blob/main/delivery/incident-response.md) |
| Security baseline | Authentication, authorization, input handling, dependency scanning | [security-guidelines.md](https://github.com/Dotfusion/engineering-docs/blob/main/security/security-guidelines.md) |
| Secrets and env vars | Adding, reading, or changing any `.env*`, deciding `NEXT_PUBLIC_` | [how-to-manage-env.md](https://github.com/Dotfusion/engineering-docs/blob/main/security/how-to-manage-env.md) |
| SAST | Configuring or interpreting Semgrep findings | [code-security-scanning.md](https://github.com/Dotfusion/engineering-docs/blob/main/security/code-security-scanning.md) |
| Data and privacy | Adding a form field, an analytics event, a log line, or a third party that receives user data | [data-and-privacy.md](https://github.com/Dotfusion/engineering-docs/blob/main/security/data-and-privacy.md) |
| Accessibility | Any UI change | [accessibility.md](https://github.com/Dotfusion/engineering-docs/blob/main/accessibility/accessibility.md) |
| Accessibility manual checks | Before sign-off on a UI change | [manual-testing-checklist.md](https://github.com/Dotfusion/engineering-docs/blob/main/accessibility/manual-testing-checklist.md) |
| Team working model | Async collaboration, handoffs, documenting decisions | [team-working-model.md](https://github.com/Dotfusion/engineering-docs/blob/main/process/team-working-model.md) |
| Design handoff | Starting build from a design, or a design change mid-build | [design-handoff.md](https://github.com/Dotfusion/engineering-docs/blob/main/process/design-handoff.md) |
| Boilerplates and templates | Starting a new project, or changing a shared boilerplate | [boilerplates-and-templates.md](https://github.com/Dotfusion/engineering-docs/blob/main/engineering/boilerplates-and-templates.md) |
| Documenting your work | Any change to behavior, setup, deployment, integrations, or operations | [documenting-your-work.md](https://github.com/Dotfusion/engineering-docs/blob/main/development/documenting-your-work.md) |
| Documentation standards | Deciding what a project must document, and where | [documentation-standards.md](https://github.com/Dotfusion/engineering-docs/blob/main/ai/documentation-standards.md) |
| Writing style | Writing any prose: docs, ADRs, PR descriptions, comments | [ai/AGENTS.md](https://github.com/Dotfusion/engineering-docs/blob/main/ai/AGENTS.md) (see also `writing-guidelines` skill) |
| Changing a standard | A standard is wrong, or you have worked around it more than once | [CONTRIBUTING.md](https://github.com/Dotfusion/engineering-docs/blob/main/CONTRIBUTING.md) (add a [CHANGELOG.md](https://github.com/Dotfusion/engineering-docs/blob/main/CHANGELOG.md) entry for a changed rule) |
| Terminology | An acronym or term is unfamiliar | [glossary.md](https://github.com/Dotfusion/engineering-docs/blob/main/engineering/glossary.md) |

## Activity-specific skills

These do work rather than routing. Invoke them directly when the task matches:

- `vercel-react-best-practices` for React and Next.js performance rules. Folder is `react-best-practices`; the skill name in its frontmatter is `vercel-react-best-practices`.
- `playwright-best-practices` for Playwright test writing, debugging, and structure (covers accessibility checks with axe-core).
- `playwright-cli` for spec-driven test generation and ad-hoc page inspection.
- `pr-review` to review a change against these standards before it merges.
- `project-readme` to generate or refresh the root `README.md`.
- `project-docs` to scaffold or audit the project's `/docs` folder.
- `writing-guidelines` to review any prose you produce.

Two more are internal. They ship in the `dotfusion-docs-private` plugin, which only Dotfusion's own developers have, so do not suggest them to a partner or a client:

- `finish-the-install-agility` for the per-project setup of the Next.js + AgilityCMS boilerplate.
- `finish-the-install-storyblok` for the per-project setup of the Next.js + Storyblok boilerplate.

## Non-negotiable rules

These apply to every change. A violation blocks merge.

1. **Never commit a secret.** No keys, tokens, or environment values in git. Manage secrets through 1Password (`op run` or `op inject`). See [how-to-manage-env.md](https://github.com/Dotfusion/engineering-docs/blob/main/security/how-to-manage-env.md).
2. **Never use `--force` or `--legacy-peer-deps`.** If a peer conflict appears, stop and report it. A workaround needs the developer's explicit agreement and a record in the project's `/docs/overrides.md` covering all five points [code-standards.md](https://github.com/Dotfusion/engineering-docs/blob/main/development/code-standards.md) requires: which package causes the conflict, why the conflict exists, why the workaround is acceptable for now, what the proper fix is, and when to revisit it.
3. **`NEXT_PUBLIC_` is a public contract.** A variable with that prefix is embedded in the browser bundle forever. Confirm public-by-design before adding it. The correct fix for "this var isn't working on the client" is a server-side route, not a public prefix.
4. **No silent error swallowing.** Every caught error is logged or surfaced with context. Distinguish expected errors from unexpected ones.
5. **Update the docs in the same PR.** Behavior, setup, deployment, or operations change means `/docs` and `README.md` change in the same pull request. The trigger-to-file-to-skill map is in [documenting-your-work.md](https://github.com/Dotfusion/engineering-docs/blob/main/development/documenting-your-work.md).
6. **Record significant decisions as ADRs.** Anything affecting architecture, delivery, operations, security, cost, or long-term maintainability goes under `/docs/decisions/NNNN-slug.md`. ADRs are immutable once accepted.
7. **Mark unknowns explicitly.** Use the literal token `Unknown:` followed by what is not confirmed. Do not guess.
8. **Pipeline is the gate.** Every PR runs install/build, lint and type-check, and tests. Required checks are enforced as branch-protection rules. Semgrep SAST is the target state for security scanning; today it is optional, since setting it up and, past the free tier, licensing it are both a cost the client has to agree to. See [code-security-scanning.md](https://github.com/Dotfusion/engineering-docs/blob/main/security/code-security-scanning.md).
9. **UI changes pass the accessibility checklist.** Target is WCAG 2.1 AA, plus the WCAG 2.2 AA criteria we have adopted on top of it (target size and focus appearance). The manual checklist enforces both. Run `eslint-plugin-jsx-a11y`, axe-core in tests, and the manual checklist from [manual-testing-checklist.md](https://github.com/Dotfusion/engineering-docs/blob/main/accessibility/manual-testing-checklist.md).
10. **Never put personal data in a log or an error report.** Log an identifier you can join against, not the request body, the form submission, or the user record. Scrub request bodies, headers, and cookies in the error tracker. See [data-and-privacy.md](https://github.com/Dotfusion/engineering-docs/blob/main/security/data-and-privacy.md).
11. **Never use production personal data outside production.** Seed development, test, and preview environments with synthetic data.
12. **Ask before assuming.** When a decision is not covered by a standard or by the developer's prior input, ask.

## Branching and pull requests

Default branch: `main`. Feature branches use a clear prefix and a short slug:

```text
feature/add-contact-form
fix/repair-vercel-build
chore/update-dependencies
docs/add-deployment-runbook
```

Pull requests are small enough to review with confidence. Each PR includes a clear title, a short description of what changed and why, testing notes, screenshots or recordings for UI changes when useful, and documentation updates in the same PR when behavior, architecture, setup, deployment, or operations change.

## Writing style for any prose

Sentence-case headings. Active voice, address the reader as "you", use "we" for team standards. Straight quotes (`"` and `'`), not curly. No em dash. American spelling. No horizontal rules between sections, and no hard-wrapped paragraphs. Do not use "easy", "simple", or "quick" to describe an action. <!-- lint-ignore --> Every code block has a language tag. Run the `writing-guidelines` skill on any document you produce, and `node scripts/lint-docs.mjs` when working inside the engineering-docs repository itself.

## Output

When this skill is invoked, produce:

- the topic row that matches the task
- the rules from the linked document that apply
- whether any non-negotiable rule is at risk
- the next concrete action

## Related

- [Dotfusion/engineering-docs](https://github.com/Dotfusion/engineering-docs)
- [Start here](https://github.com/Dotfusion/engineering-docs/blob/main/start-here.md)
- [Glossary](https://github.com/Dotfusion/engineering-docs/blob/main/engineering/glossary.md)
- [Plugin setup](https://github.com/Dotfusion/engineering-docs/blob/main/ai/PLUGIN-SETUP.md)
- [Contributing](https://github.com/Dotfusion/engineering-docs/blob/main/CONTRIBUTING.md)
