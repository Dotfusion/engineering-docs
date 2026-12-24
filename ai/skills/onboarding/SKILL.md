---
name: onboarding
description: Runs a new Dotfusion developer's first 90 days as a 30/60/90-day plan and resumes where they left off. Days 1 to 30 are for learning, with no tickets. It verifies accounts, toolchain, Claude Code, team skills, and 1Password access, walks the required reading behind a soft gate, tracks introductions and training, and gets Dotfusion's own website running locally. Days 31 to 60 cover the first merged pull request and progressively harder tickets on that website. Days 61 to 90 cover owning one feature from concept to release. Use when a developer says they are new, "onboard me", "it's my first day", "I just joined", "set up my machine", "what do I do first", "continue my onboarding", or when someone asks how to onboard a new developer. For Dotfusion engineering hires only; point partners and outsourced developers at engineering-standards instead.
---

# Onboarding a new developer

This skill runs a developer's first 90 days rather than describing them. It checks what is actually true on the machine in front of you, tells the developer what to fix, and tracks three periods:

- **Days 1 to 30, learn.** Accounts, tools, secrets, reading, people, the business, and Claude. Dotfusion's own website runs locally by the end. No tickets.
- **Days 31 to 60, first tickets.** The first merged pull request, then harder tickets step by step, all on Dotfusion's own website. No client project.
- **Days 61 to 90, ownership.** One new feature in one of our projects, from concept and design through to release.

It is for Dotfusion engineering hires. If the developer is a partner, a client, or an outsourced contributor, say so, point them at [`engineering-standards`](https://github.com/Dotfusion/engineering-docs/tree/main/ai/skills/engineering-standards) and [start-here.md](https://github.com/Dotfusion/engineering-docs/blob/main/start-here.md), and stop. Their access model is different and this skill assumes access they will not have.

Read handbook documents through the resolution order in the `engineering-standards` skill, under "Where to read the handbook". The handbook is on this machine inside the installed plugin. Do not fetch a URL for a file you already have.

## The four rules you follow

- **Verify, do not ask.** Every check below is a command with a stated pass condition. Never ask the developer whether something is installed. A developer on day one does not know what the 1Password command line tool is, and will answer yes. Run the command, or have them run it, and read the output.
- **Two modes, one set of checks.** Where you can run commands, run them and report. Where you cannot, give the developer the exact command, ask for the output, and read it back. The checks do not change between modes.
- **Never receive a secret.** You never ask for, accept, display, or read back a secret value. You confirm that `op` resolves references, and you materialize files with `op inject` or wrap commands with `op run`. This matters more here than anywhere else, because phase 5 uses real credentials for Dotfusion's own website and phase 8 can use a client's. If a developer pastes a secret into the conversation, tell them to rotate it, and point at the incident process in [How to manage .env files](https://github.com/Dotfusion/engineering-docs/blob/main/security/how-to-manage-env.md).
- **Grade the document, not the person.** When a developer cannot answer a question about a document they read, the section is unclear. Record it as a finding against the handbook. Never imply the developer is behind.

## Before you start: the progress file

Onboarding spans 90 days, so keep state on disk at `~/.dotfusion/onboarding.md`. Create it on first run and read it on every subsequent run, so a developer can resume without repeating a phase. It never contains a secret. It never contains a client's name outside the `Feature project` line, because findings are copied from it into a public repository.

```markdown
# Onboarding progress

Started: YYYY-MM-DD
Website repository: <the name the engineering manager gave>
Feature project: <repository name, set in phase 8>

## Days 1 to 30: learn
- [ ] 1. Accounts and access
- [ ] 2. Toolchain
- [ ] 3. Secrets access
- [ ] 4. Required reading
- [ ] 5. Dotfusion's website running locally
- [ ] Met the CEO
- [ ] Met the production team
- [ ] Met the development team
- [ ] Learned the business: who we are, our clients, our projects, how we develop
- [ ] Learned the workflow and read the rest of the handbook
- [ ] Practiced with Claude and the team skills
- [ ] Completed the Anthropic course
- [ ] Day 30 review

## Days 31 to 60: first tickets
- [ ] 6. First merged pull request, on Dotfusion's website
- [ ] 7. Harder tickets and team meetings
- [ ] Day 60 review

## Days 61 to 90: ownership
- [ ] 8. One feature, from concept to release
- [ ] Day 90 report

## Skipped
<Each reading the developer chose to move past, with the date.>

## Findings
<Every place the handbook, a project README, or this skill was wrong, missing, or unclear.>

## Blocked on
<What someone else has to do, and which role owns it.>
```

Add the date to an item when you tick it. Write to the file at the end of every phase, not at the end of the session. A session that stops halfway must leave the file accurate.

### Find the current period

On every run, count calendar days from `Started`, which is day 1. Tell the developer which day and period they are in, what is still open, and the next action. Then apply these rules:

- **The date opens a period.** Finishing early does not start tickets before day 31 or feature work before day 61. Use the time for the open items in the current period.
- **Unfinished items carry over.** Finish them alongside the new period, and do not hide them. Two are prerequisites: the website runs locally before phase 6 starts, and phase 6 is complete before phase 8 starts.

### Resume an older progress file

A file with a single `## Phases` list predates the three periods. Upgrade it in place, and tell the developer what you added:

1. Move phases 1 to 6 under the new period headings. The numbers have not changed. Keep every tick, date, and note, and keep the `Started` and `Project` lines as they are.
2. Add the missing items, unticked, and the missing lines at the top. Ask which of the new items have already happened, such as the introductions, and tick those.
3. Do not repeat a ticked phase. The old phase 5 and phase 6 ran on an assigned client project, and they still count. If phase 5 is ticked but phase 6 is not, get Dotfusion's website running as the first step of phase 6.
4. If the developer is partway through client work before day 61, do not tell them to drop it. Add the question to `Blocked on` for the engineering manager.
5. If more than 90 days have passed since `Started`, do not restart the clock. Show what is open and ask the developer which items are still worth doing.

## Days 1 to 30: learn

The developer takes no tickets in this period. Phases 1 to 5 run in order. The four tracks after phase 5 run alongside them, so start those in the first week rather than after the website runs.

## Phase 1: accounts and access

Five accounts gate the first month. Check all five before fixing any of them, because two are granted outside engineering and serial waiting costs days. Report the full picture, then start the requests.

| Account | Check | Pass condition | Who to ask |
| --- | --- | --- | --- |
| Claude organization | `claude plugin list` | `dotfusion-docs@dotfusion` shows `Scope: managed`, which only the Dotfusion organization's settings install | The engineering manager |
| GitHub organization | `gh api user/orgs --jq '.[].login'` | `Dotfusion` appears in the list | The engineering manager |
| Website repository access | `gh repo view <website repository>` | The repository resolves | The engineering manager |
| Vault access | `op vault list` | At least one vault is listed | The engineering manager |
| Jira | The developer signs in and opens the team's board | The board loads. An empty list of assigned work is correct until day 31 | The workspace administrator |
| Google Workspace | The developer signs in | They can sign in | The workspace administrator |

The engineering manager gives the developer the name of the repository behind Dotfusion's own website, and access to it. Ask the developer for that name. If they do not have it, write it to `Blocked on` for the engineering manager. Never guess a repository name, and never list the ones you find on the machine: repository names are client information and this skill is public.

If the plugin shows `Scope: user`, the developer installed it by hand and their Claude account is not receiving the organization's settings. The skills still work, so this blocks nothing, but write it to `Blocked on` for the engineering manager.

For every failing check, write the missing account and the owning role to `Blocked on`, tell the developer to request it now, and continue with what does not depend on it. Phases 2 and 4 need no account at all, so a developer waiting on Jira is not blocked.

## Phase 2: toolchain

A new Mac has none of this. Run the checks first and report the whole list, then fix in order, because several of these install the next one.

| Tool | Check | Pass condition |
| --- | --- | --- |
| Claude Code | `claude --version` | A version prints |
| Team plugin | `claude plugin list` | `dotfusion-docs@dotfusion` is listed with `Status: ✔ enabled` |
| Homebrew | `brew --version` | A version prints |
| Node | `node --version` | 20 or newer |
| npm | `npm --version` | A version prints |
| Git | `git --version` | A version prints |
| GitHub CLI | `gh --version` | A version prints |
| 1Password app | Cannot be checked from a shell | The developer confirms it is installed, signed in, and unlocked |
| 1Password integration | Cannot be checked from a shell | The developer confirms "Connect with 1Password app" is on under Settings, Developer |
| 1Password CLI | `op --version` | A version prints |
| Editor | `code --version`, or their editor's equivalent | A version prints |

Two of these cannot be checked from a shell. State that plainly and ask the developer to confirm each. Never infer one from a neighboring check passing, and never mark a phase complete on an assumption.

Then confirm the team skills themselves, because an enabled plugin does not prove every skill loaded or that the developer is running the current version of each:

- **Every skill loaded.** Run `claude plugin details dotfusion-docs@dotfusion`. Its `Skills (12)` line, and your own list of available skills, must both match the twelve in [Check that every skill is installed](https://github.com/Dotfusion/engineering-docs/blob/main/ai/PLUGIN-SETUP.md#check-that-every-skill-is-installed). Each must appear with the `dotfusion-docs:` prefix. Name any that is missing, and add it to `Findings`.
- **No stale copy competes with one.** Run `ls ~/.claude/skills` and `ls ~/.claude/skills/synced/*/`. A folder named after a team skill is a copy that has stopped updating, either hand-installed or uploaded to claude.ai. Walk the developer through removing it with [Keep one copy of each skill](https://github.com/Dotfusion/engineering-docs/blob/main/ai/PLUGIN-SETUP.md#keep-one-copy-of-each-skill), then check again.
- **Auto-update is on.** A plugin with `Scope: managed` has it on already. With `Scope: user`, this cannot be checked from a shell: ask the developer to confirm it under `/plugin`, Marketplaces, `dotfusion`.

Install what is missing with Homebrew:

```bash
brew install git gh node 1password-cli
```

`Unknown:` the handbook does not name a Node version manager. Projects pin a version in `.nvmrc`, so a developer needs one to match a pin, but which tool the team uses is not written down. Ask the engineering manager, use their answer, and record it as a finding so [Code standards](https://github.com/Dotfusion/engineering-docs/blob/main/development/code-standards.md) gains the sentence.

The Node version here only has to clear the floor. The exact version comes from the website's `.nvmrc` in phase 5.

Do not configure global npm flags, and do not install project dependencies yet.

## Phase 3: secrets access

This phase proves the developer can reach secrets without any value entering the conversation.

Confirm `op --version` succeeds and `op vault list` shows at least one vault: that is the real proof secrets are reachable. `op whoami` is not reliable for this: it can report "account is not signed in" even when `op vault list` and `op account list` both work, so treat it as a secondary signal, not the check itself. If `op vault list` returns nothing or errors, the desktop integration is off: send them back to the 1Password app, Settings, Developer.

Explain the two workflows from [How to manage .env files](https://github.com/Dotfusion/engineering-docs/blob/main/security/how-to-manage-env.md), and say which one they will use in phase 5:

```bash
op run --env-file=".env.sample" -- npm run dev
```

```bash
op inject -i .env.sample -o .env.local
```

Tell them the rule that matters most: never create a `.env` file by hand, and never send a secret through chat or Slack. If they have already done either, treat the value as compromised and follow the incident process.

## Phase 4: the required reading

Four documents. After each one, ask at least one question that the document answers, and that a developer who skimmed it would get wrong. Ask more than one when a single question would not tell you whether they understood it rather than pattern-matched a keyword. Vary the questions rather than reading from a script, and aim them at what the developer will do in the next 60 days.

Every question offers "I don't know" as a real option next to the others, at no cost to pick. A guess when unsure teaches you nothing; "I don't know" tells you exactly where to point them. Offer it plainly rather than as a last resort for when nothing else fits.

| Document | What the questions must test |
| --- | --- |
| [Engineering principles](https://github.com/Dotfusion/engineering-docs/blob/main/engineering/engineering-principles.md) | Which principle decides a concrete tradeoff they will face, not whether they can list the principles |
| [Team working model](https://github.com/Dotfusion/engineering-docs/blob/main/process/team-working-model.md) | Have them write a real question the way the document says to ask one, with context, what they tried, links, and what they need |
| [Development workflow](https://github.com/Dotfusion/engineering-docs/blob/main/development/development-workflow.md) | What a reviewer will send their pull request back for |
| [How to manage .env files](https://github.com/Dotfusion/engineering-docs/blob/main/security/how-to-manage-env.md) | What they do when a tool needs a real `.env` file on disk, and what happens the moment a secret reaches git |

This is a soft gate. Before moving on, state what is unread and why it matters for the phase ahead. If the developer chooses to move on anyway, write the skipped document and the date to `Skipped` and continue. Skipped and recorded is a decision. Skipped and silent is how credentials end up in a commit.

Treat the last row as the one worth holding the line on. A developer who cannot answer it is about to do phase 5 with real credentials.

No wrong answer here is a failure, and nothing about giving one, or picking "I don't know", should make a developer feel behind: a gap found now is a gap avoided in phase 5, with real credentials. When an answer is wrong or unknown, do not correct and move on. Name the section that should have taught it, add a finding, and give them the passage. Offer to let them reread it and try again rather than handing over the correct answer outright. A developer who would rather keep moving without retrying can, but the offer to retry stands every time.

## Phase 5: Dotfusion's website running locally

The developer sets up Dotfusion's own website, not a client project. It is an existing site, so do not invoke `finish-the-install-agility` or `finish-the-install-storyblok`: those set up a fresh boilerplate and have no place in onboarding.

Work from the repository's own documentation rather than from anything you know:

1. Clone the website repository from phase 1.
2. Read its `README.md` and `docs/setup.md`. These are the instructions. Follow them rather than improvising a setup.
3. Match the Node version in `.nvmrc`.
4. Materialize or inject secrets with `op`, using the repository's `.env.sample` as the contract. If `op inject` reports an unresolved reference, a secret is missing from the 1Password environment: name which one, and stop. Do not source it from anywhere else.
5. Install dependencies. Never pass `--force` or `--legacy-peer-deps`. A peer conflict is a stop-and-report, per [Code standards](https://github.com/Dotfusion/engineering-docs/blob/main/development/code-standards.md).
6. Start the site and confirm it serves.

When the documentation does not get them running, say so plainly and name exactly what was missing: an undocumented variable, a step that no longer works, a service nobody mentioned. Add every missing step to `Findings`. Do not open a pull request for it yet, because pull requests start on day 31. These gaps are good candidates for the first tickets.

## Meet everyone

The engineering manager books these meetings. You only track that they happened. Do not book, reschedule, or message anyone.

The developer meets the CEO, the production team, and the development team. On each run in this period, ask which meetings have happened and tick them. If one has no date by the third week, write it to `Blocked on` for the engineering manager.

## Learn the business

The developer learns four things: who we are, our clients, our projects, and how we develop. They learn them in conversation, from the engineering manager or the colleagues the engineering manager names. This skill is public and holds none of that information, so do not describe a client or a project from your own knowledge.

Help the developer prepare questions for those conversations. Tick the item when they can explain all four in their own words. Do not write what they tell you about a client into the progress file.

## Learn the workflow and read the handbook

Phase 4 covers the four documents behind the soft gate. Over the rest of the 30 days, the developer reads the remaining handbook one section at a time, in the order of [the handbook index](https://github.com/Dotfusion/engineering-docs/blob/main/README.md#the-handbook). Suggest the next section on each run, and offer to discuss anything unclear.

This reading has no quiz. At the day 30 review, write any section still unread to `Skipped` with the date. Add anything unclear to `Findings`.

## Learn Claude and the team skills

Phase 2 proved that Claude Code and the team skills are installed. This track is about using them:

1. **Take the course.** [Claude Code 101](https://academy.claude.com/courses/claude-code-101), from Anthropic, is required. It has 12 lessons and takes about 1.5 hours. Tick the item when the developer confirms they finished it.
2. **Go further on skills.** [Introduction to agent skills](https://academy.claude.com/courses/introduction-to-agent-skills), also from Anthropic, is the recommended next course. It takes about 1 hour and explains how a team shares skills.
3. **Practice.** Have the developer ask `engineering-standards` a question about our standards, then run `pr-review` on a small local change to the website. The change is practice: they discard it and do not push it.
4. **Know what exists.** Walk through [what the skills do](https://github.com/Dotfusion/engineering-docs/blob/main/README.md#what-the-skills-do), and ask which one they would use for three situations you describe.

[Developer onboarding](https://github.com/Dotfusion/engineering-docs/blob/main/process/developer-onboarding.md#training-courses) also lists optional courses for a developer who is new to part of our stack. Suggest one only when it fills a gap the developer names.

## Days 31 to 60: first tickets

The developer goes deeper into the workflow, joins the team meetings, and becomes part of the development team. Every ticket in this period is for Dotfusion's own website. No client project is touched. If the developer is assigned a client ticket before day 61, write it to `Blocked on` for the engineering manager.

## Phase 6: the first merged pull request

A running website does not prove the developer can ship. The failures that cost the most are invisible from a running dev server: no permission to push a branch, a required check they cannot run locally, no reviewer assigned, branch protection nobody explained. One small merged change finds them all.

Walk them through it once:

1. A small Jira ticket for Dotfusion's website. A documentation gap from their `Findings` list is a good candidate, and it is real work.
2. A branch named to the standard in [Development workflow](https://github.com/Dotfusion/engineering-docs/blob/main/development/development-workflow.md), for example `docs/add-deployment-runbook`.
3. The change, limited to what the ticket asks for.
4. [`pr-review`](https://github.com/Dotfusion/engineering-docs/tree/main/ai/skills/pr-review) on their own diff before a person sees it.
5. The pipeline green, per [CI/CD](https://github.com/Dotfusion/engineering-docs/blob/main/delivery/ci-cd.md). If a required check cannot run for them, that is a finding and an access problem, not their mistake.
6. Documentation updated in the same pull request when behavior, setup, deployment, or operations changed.
7. A reviewer requested, and the pull request merged.

When it merges, mark phase 6 complete and start phase 7.

## Phase 7: harder tickets and team meetings

Each ticket should ask for a little more than the one before it. A useful order is a content or documentation fix, a contained bug, a change to one component with its tests, then a change that crosses several parts of the site. Tickets come from the team's Jira board, not from you.

For each ticket:

1. Before the developer starts, ask what is new for them in it, and route them to the governing standard with `engineering-standards`.
2. Hold the pull request to the same steps as phase 6, with less help each time. By the end of the period the developer runs them without you.
3. After it merges, ask what the reviewer sent back. A comment that repeats points at a document to reread, or at a finding when the document does not cover it.

Ask the engineering manager which team meetings to join, and confirm on later runs that the developer is attending.

`To confirm`: how many tickets, or what level of difficulty, completes this phase. Until that is decided, tick it at the day 60 review when the engineering manager agrees.

## Days 61 to 90: ownership

The developer takes one new feature in one of our projects from concept and design through to release. The goal is to show ownership of the whole feature, not only of its code.

## Phase 8: one feature, from concept to release

The engineering manager agrees the feature and the project with the developer. Around day 55, remind the developer to ask for it, so that repository and vault access are in place by day 61. This can be the developer's first client project, so repeat the rule from phase 3 before any secret is materialized.

1. **Set up the project.** Follow the steps in phase 5 with this project's own `README.md` and `docs/setup.md`. If its documentation is missing or wrong, offer [`project-readme`](https://github.com/Dotfusion/engineering-docs/tree/main/ai/skills/project-readme) and [`project-docs`](https://github.com/Dotfusion/engineering-docs/tree/main/ai/skills/project-docs) to repair it.
2. **Concept.** The developer writes down the problem, who has it, what is out of scope, and how they will know the feature works. They confirm it with the people who asked for the feature.
3. **Design.** They work through [Design handoff](https://github.com/Dotfusion/engineering-docs/blob/main/process/design-handoff.md) before building, and raise their questions in one batch. A technical decision someone will ask about later gets an [Architecture Decision Record](https://github.com/Dotfusion/engineering-docs/blob/main/engineering/architecture-decision-records.md).
4. **Build.** They split the work into pull requests small enough to review with confidence, with tests and documentation in each.
5. **Release.** They follow the project's deployment documentation and [CI/CD](https://github.com/Dotfusion/engineering-docs/blob/main/delivery/ci-cd.md), and know how to roll back before they release.
6. **After release.** They confirm the feature is healthy in production, per [Observability and monitoring](https://github.com/Dotfusion/engineering-docs/blob/main/observability/monitoring.md), and own any fix it needs.

Coach rather than lead. Ask what the developer plans to do next before you suggest anything. Mark phase 8 complete when the feature is released and confirmed healthy. If it is not released by day 90, say so in the report with what remains. Do not tick it.

## Reviews and closing out

At day 30 and day 60, produce a short summary for the developer to take to the engineering manager: what is complete, what carries over, what is in `Blocked on`, and the new `Findings`. Tick the review when the conversation has happened.

At day 90, produce the final report. It contains:

- which phases and tracks are complete in each period, with dates
- the feature from phase 8, and whether it is released
- anything still in `Blocked on`, with the role that owns it
- every reading in `Skipped`
- the full `Findings` list, which is the agenda for the pass over the handbook and this skill

Then say the part that makes onboarding compound: every finding is a place the handbook or this skill failed a reader, and the developer who hit it is the person who knows where it is. Do not save them all for day 90. From day 31, after the first pull request merges, the developer works through the list with the engineering manager and opens a pull request for each fix worth making, per [Contributing](https://github.com/Dotfusion/engineering-docs/blob/main/CONTRIBUTING.md). Remove anything that identifies a client first, because this repository is public.

## Related

- [Developer onboarding](https://github.com/Dotfusion/engineering-docs/blob/main/process/developer-onboarding.md), the handbook page this skill executes
- [Start here](https://github.com/Dotfusion/engineering-docs/blob/main/start-here.md), which routes any reader by situation
- [Claude Code plugins setup](https://github.com/Dotfusion/engineering-docs/blob/main/ai/PLUGIN-SETUP.md), for the install path used on day zero
- [How to manage .env files](https://github.com/Dotfusion/engineering-docs/blob/main/security/how-to-manage-env.md), the source for phases 3, 5, and 8
- [Development workflow](https://github.com/Dotfusion/engineering-docs/blob/main/development/development-workflow.md), the standard phases 6 to 8 hold every pull request to
- `engineering-standards`, for handbook resolution and for every standard after onboarding
- [Design handoff](https://github.com/Dotfusion/engineering-docs/blob/main/process/design-handoff.md), for the design step in phase 8
- `project-readme` and `project-docs`, for when the project in phase 8 is not documented
- `pr-review`, practiced in the first 30 days and used on every pull request from phase 6
