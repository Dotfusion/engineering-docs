# Developer onboarding

This document covers a new developer's first 90 days: the accounts they need and who grants each, the tools they install on day zero, where the `onboarding` skill takes over, and what is expected by day 30, day 60, and day 90. It exists so that onboarding does not depend on whoever happens to be available that morning.

Onboarding is for Dotfusion engineering hires. Partners, clients, and outsourced developers are covered by the [For partners and clients](../README.md#for-partners-and-clients) section of the handbook index and by [`engineering-standards`](../ai/skills/engineering-standards/), which states the rules we hold a change to without granting access to anything.

The `onboarding` skill ships in our private plugin, `dotfusion-docs-private`, because only our own developers use it. This page is the public description of the same plan.

## The 30/60/90-day plan

| Period | Focus | What you work on | Done when |
| --- | --- | --- | --- |
| Days 1 to 30 | Learn | No tickets. Accounts, tools, reading, people, the business, and Claude | Dotfusion's own website runs on your machine, and you know who we are and how we work |
| Days 31 to 60 | First tickets | Dotfusion's own website only, starting small and getting harder. No client project | Your first pull request has merged, and you handle harder tickets with less help |
| Days 61 to 90 | Ownership | One new feature in one of our projects | You took it from concept and design through to release |

You start on our own website because it lets you learn the workflow before a client depends on your work.

## Day zero: accounts and access

Five accounts, and nothing else, gate the first month. Ask for all five on your first morning, because two of them are granted by someone outside engineering and waiting on them serially costs days.

| Account | What it unlocks | Who grants it |
| --- | --- | --- |
| Claude, in the Dotfusion organization | Claude Code, and our team skills, which the organization installs for you when you sign in | The engineering manager |
| GitHub organization membership | The handbook, our internal skills, the boilerplates, and our project repositories, once you are added to each | The engineering manager |
| 1Password team and vault access | Every secret you will need, and the `op` workflow that replaces `.env` files | The engineering manager (`To confirm`) |
| Jira | The team's board, and your tickets from day 31 | The workspace administrator |
| Google Workspace | Product context and business decisions, which live outside engineering | The workspace administrator |

Repository access is separate from organization membership. The engineering manager gives you the name of the repository behind Dotfusion's own website, and access to it. Expect to be added per repository rather than to everything at once.

## Day zero: tools

Install in this order. Each step needs only what the step before it installed, so a new machine with nothing on it can follow the list. When you finish step 9, every team skill is installed and updates itself.

1. **Install the Claude desktop app.** It requires nothing else installed first.
2. **Install the Claude Code command line client.** Open the macOS Terminal app and run the installer:

```bash
curl -fsSL https://claude.ai/install.sh | bash
```

Then confirm it installed: `claude --version` prints a version.

3. **Install Homebrew, git, and the GitHub command line tool.** Three of our skills come from a private GitHub repository, so your machine needs git and a GitHub sign-in before Claude Code can install them. The first command below installs Homebrew. Follow the instructions it prints at the end, which add `brew` to your shell. The second installs the two tools:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
brew install git gh
```

4. **Sign in to GitHub.** Accept the invitation to the Dotfusion GitHub organization first, the second account in the table above. Then run the commands below. The first signs you in: choose HTTPS when it asks for a protocol. The second stores the credential where git finds it. The third tells Claude Code to use that credential instead of trying an SSH key first:

```bash
gh auth login
gh auth setup-git
echo 'export CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1' >> ~/.zshrc
```

Open a new Terminal window so the setting applies, then confirm you can read the private repository. The command below must print a commit hash and must not ask for a password. If it fails, ask the engineering manager for access to that repository:

```bash
GIT_TERMINAL_PROMPT=0 git ls-remote https://github.com/Dotfusion/engineering-docs-private.git
```

5. **Sign in to Claude with your Dotfusion account.** Run `claude` in Terminal and sign in with the Claude account in the Dotfusion organization, the first account in the table above. Do not sign in with a personal Claude account. Our skills come from the organization's settings, so a personal account signs in without them.
6. **Restart Claude Code once.** Quit it, then run `claude` again. Signing in downloads the organization's settings, which install our two plugins from the `dotfusion` marketplace with auto-update on: `dotfusion-docs` from this repository, and `dotfusion-docs-private` from the private one. Those settings apply when Claude Code starts, so the plugins install on this second start, not on the first.
7. **Confirm our plugins installed themselves.** In Terminal, run:

```bash
claude plugin list
```

The check passes when `dotfusion-docs@dotfusion` and `dotfusion-docs-private@dotfusion` both appear with `Scope: managed` and `Status: ✔ enabled`. If they do, skip to step 9.

8. **Only if a plugin is still missing, install it yourself.** Tell the engineering manager as well, because it means the organization's settings did not reach your account. If only the private plugin is missing, repeat the check at the end of step 4 first, since a missing GitHub sign-in is the usual cause. Then start a Claude Code session with `claude` and type the commands below for the plugin you are missing. The first installs the public plugin, the second the private one, and the third loads them into the session:

```text
/plugin install dotfusion-docs --marketplace Dotfusion/engineering-docs
/plugin install dotfusion-docs-private@dotfusion
/reload-plugins
```

Then turn auto-update on: run `/plugin`, open the Marketplaces tab, select `dotfusion`, and choose "Enable auto-update". Third-party marketplaces have auto-update off by default, so without this your skills stay pinned to today and stop matching the handbook.

9. **Check that every skill loaded.** In Terminal, run the two commands below. Each prints a plugin's components. The first must print `Skills (9)` and the second `Skills (3)`, and together they must name every skill in [the two lists](../ai/PLUGIN-SETUP.md#check-that-every-skill-is-installed). If one is missing, follow [the plugin troubleshooting](../ai/PLUGIN-SETUP.md#troubleshooting).

```bash
claude plugin details dotfusion-docs@dotfusion
claude plugin details dotfusion-docs-private@dotfusion
```

10. **Run the onboarding skill:**

```text
/dotfusion-docs-private:onboarding
```

Everything after this point is the skill's job, including the required reading. You do not need to work out what comes next.

Install team skills only through the plugins. Do not copy a skill into `~/.claude/skills`, and do not upload one to claude.ai. A copy stops updating but keeps the same name, so it competes with the plugin version and Claude can follow the outdated one without telling you. [Keep one copy of each skill](../ai/PLUGIN-SETUP.md#keep-one-copy-of-each-skill) explains how to find and remove one.

The rest of the toolchain, meaning Node, the 1Password app and command line tool, and your editor, is installed during the skill rather than before it, because the skill checks each one and gives you the command that fixes what is missing. It checks Homebrew, `git`, and `gh` again as well. See [Code standards](../development/code-standards.md#toolchain) for the versions we build against.

## What the skill does

The skill runs the whole 90 days. It keeps your progress in a file on your machine, so run it again whenever you want to know what comes next. It verifies rather than instructs wherever it can: a check is a command with a stated pass condition, so a step is either confirmed or reported as missing, never assumed.

### Days 1 to 30: learn

Five phases, in order:

1. **Accounts and access.** Confirms the five accounts above resolve, and names the role to ask when one does not.
2. **Toolchain.** Claude Code and our two plugins, including that every team skill loaded and no stale copy competes with one. Then Homebrew, Node, npm, `git`, `gh`, the 1Password desktop app and command line tool, and your editor.
3. **Secrets access.** Confirms `op` works and that you can reach a vault you were added to. No secret value is ever discussed, pasted, or read back.
4. **The required reading.** The four documents below, each followed by at least one question the document answers.
5. **Dotfusion's website running.** Clone our own website's repository, pull its secrets through `op`, follow its `README.md` and `/docs/setup.md`, and start it locally.

Four tracks run alongside the phases:

- **Meet everyone.** The CEO, the production team, and the development team. The engineering manager books the meetings, and the skill tracks that they happened.
- **Learn the business.** Who we are, our clients, our projects, and how we develop. You learn this in conversation, from the engineering manager or the colleagues they name, because this handbook is public and holds no client information.
- **Learn the workflow and read the handbook.** After the required reading, read the rest one section at a time, in the order of the [handbook index](../README.md#the-handbook).
- **Learn Claude and the team skills.** Practice with the skills, and complete the required course in [Training courses](#training-courses).

### Days 31 to 60: first tickets

You go deeper into the workflow, join the team meetings, and work as part of the development team. Every ticket is for Dotfusion's own website:

6. **Your first merged pull request.** A small ticket, a branch named to the standard, `pr-review` on your own diff, the required checks, and a reviewer.
7. **Harder tickets.** Each one asks for a little more than the last, and the skill helps a little less.

### Days 61 to 90: ownership

8. **One feature, from concept to release.** You agree a feature with the engineering manager, then own its concept, design, build, release, and the check that it is healthy in production.

## The required reading

These four are a soft gate. The skill states what is unread and why it matters before moving on, and if you choose to move on anyway it records the skip rather than dropping it. Reading them later is a decision, not an oversight.

1. [Engineering principles](../engineering/engineering-principles.md). The ideas everything else follows from.
2. [Team working model](../process/team-working-model.md). Roles, and how a team spread across time zones makes progress without waiting on each other.
3. [Development workflow](../development/development-workflow.md). Branching, pull requests, and what a reviewer will ask you about.
4. [How to manage .env files](../security/how-to-manage-env.md). Read this one before phase 5, because it is the difference between pulling secrets correctly and committing credentials.

Keep the [Glossary](../engineering/glossary.md) open for the first month. It defines every acronym the handbook uses.

## Training courses

One course is required in your first 30 days: [Claude Code 101](https://academy.claude.com/courses/claude-code-101), from Anthropic. It is written for developers new to coding with AI, and covers daily workflows, context, code review, and skills in about 1.5 hours.

We recommend [Introduction to agent skills](https://academy.claude.com/courses/introduction-to-agent-skills) next, also from Anthropic. It takes about 1 hour and explains how skills like ours are built and shared.

The rest are optional. They come from Master.dev, formerly Frontend Masters. Pick one when it covers a part of our stack that is new to you:

| Course | Length | Take it when |
| --- | --- | --- |
| [Claude Code](https://master.dev/courses/claude-code/) | About 2 hours, free with an account | You want more depth on configuration, permissions, and subagents |
| [Website Accessibility, v3](https://master.dev/courses/accessibility-v3/) | About 2.5 hours | You have not built to WCAG before |
| [React and TypeScript, v3](https://master.dev/courses/react-typescript-v3/) | About 4.5 hours | You know React but have not typed it |
| [Playwright: Automated Testing & AI Workflows](https://master.dev/courses/playwright/) | About 4.5 hours | You have not written end-to-end tests with Playwright |

Dotfusion pays for Master.dev, so do not buy a membership yourself. Ask the engineering manager for access.

## Where onboarding ends

Onboarding ends at day 90, with a feature you own in production. Not when the website runs, and not when your first pull request merges.

Each period proves something the one before it cannot. A running website does not show that you can push a branch, pass the required checks, or get a review, which is why your first merged pull request matters. A merged ticket does not show that you can decide what to build, plan it, and stand behind it after release, which is why the last 30 days are one whole feature.

At day 30 and day 60, the skill gives you a short summary to review with the engineering manager. Anything unfinished carries over and stays visible. If your feature is not released by day 90, the final report says what remains.

## What you are expected to leave behind

Every place you got stuck is a defect in this handbook or in the skill, not in you. The skill records those as findings while you work, in the progress file on your machine.

Record a finding the day you hit it, because you will soon forget where it was. After your first pull request merges, work through the list with the engineering manager and open a pull request for each fix worth making. This repository is public, so leave out anything that identifies a client.

## Related

- [Start here](../start-here.md), which routes any reader by situation
- [Claude Code plugins setup](../ai/PLUGIN-SETUP.md), for the organization-wide install and for authoring skills
- [Code standards](../development/code-standards.md), for the toolchain versions
- [How to manage .env files](../security/how-to-manage-env.md), for the secret workflow used in phases 3, 5, and 8
- [Development workflow](../development/development-workflow.md), for the standard your pull requests are held to from phase 6
- [Team working model](team-working-model.md), for how the team expects questions to be asked
- [Design handoff](design-handoff.md), for the design step of your feature in phase 8
