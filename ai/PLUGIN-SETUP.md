# Dotfusion Claude Code plugins setup

Our team skills are distributed as two Claude Code plugins from one marketplace. The marketplace is named `dotfusion` and is this repository (`Dotfusion/engineering-docs`). The `dotfusion-docs` plugin is this repository, and holds the nine public skills. The `dotfusion-docs-private` plugin is a private repository, and holds the three skills only our own developers use. The skill is the source of truth; `ai/documentation-standards.md` is the human-readable explainer that points back to it.

This page covers how the plugin reaches a developer, how to check that every skill is installed, and how to author skills. A new developer follows [Developer onboarding](../process/developer-onboarding.md), which links here for the checks.

## How the organization installs the plugin

This is how Dotfusion is set up today. The marketplace and both plugins are registered in the Claude organization's server-managed settings. When a developer signs in to Claude Code with their Dotfusion account, Claude Code downloads those settings. They apply when Claude Code starts, so both plugins install the next time the developer starts Claude Code after signing in, and then stay updated on every push to the `main` branch of their repository. The developer types no install command. In `claude plugin list`, each plugin shows `Scope: managed`.

The managed settings contain:

```json
{
  "extraKnownMarketplaces": {
    "dotfusion": {
      "source": { "source": "github", "repo": "Dotfusion/engineering-docs" },
      "autoUpdate": true
    }
  },
  "enabledPlugins": {
    "dotfusion-docs@dotfusion": true,
    "dotfusion-docs-private@dotfusion": true
  }
}
```

`autoUpdate: true` is the important part: third-party marketplaces have auto-update off by default, so without it developers would have to refresh manually.

A developer signed in with a personal Claude account does not receive these settings, and has no team skills until they sign in with their Dotfusion account.

This repository is public, so its background auto-updates work with no extra setup. The private plugin is different, because it is cloned from a private repository. See [The private plugin](#the-private-plugin).

## Install the plugin yourself

Use this only when `claude plugin list` does not show `dotfusion-docs@dotfusion` after you sign in with your Dotfusion account and restart Claude Code once. Tell the engineering manager as well, because it means the organization's settings did not reach your account.

Start a Claude Code session with `claude`, then type these two commands. The first installs the plugin from this repository's marketplace, and the second loads it into the current session:

```text
/plugin install dotfusion-docs --marketplace Dotfusion/engineering-docs
/reload-plugins
```

The one-step install needs Claude Code 2.1.275 or later. On an earlier version, add the marketplace first with `/plugin marketplace add Dotfusion/engineering-docs`, then run `/plugin install dotfusion-docs@dotfusion`.

Then turn auto-update on: run `/plugin`, open the Marketplaces tab, select `dotfusion`, and choose "Enable auto-update". The plugin now shows `Scope: user` in `claude plugin list`.

## The private plugin

Three skills are for our own developers only: `onboarding`, `finish-the-install-agility`, and `finish-the-install-storyblok`. They ship in a second plugin, `dotfusion-docs-private`, whose source is the private repository `Dotfusion/engineering-docs-private`. The same `dotfusion` marketplace lists it, so there is no second marketplace to add.

The organization's managed settings enable it as `dotfusion-docs-private@dotfusion`, so it installs itself like the public plugin, once the access below is in place. If `claude plugin list` does not show it, fix the access first, then install it from a Claude Code session:

```text
/plugin install dotfusion-docs-private@dotfusion
/reload-plugins
```

### Access the private plugin needs

Installing or updating the plugin clones the private repository with the git on your machine. Claude Code has no GitHub token of its own and never prompts for one, so two things must be true first:

- **Your GitHub account can read `Dotfusion/engineering-docs-private`.** The engineering manager grants it.
- **git reaches GitHub without asking you anything.** Sign in once with the GitHub CLI.

The first command below signs you in. The second stores the credential where git finds it:

```bash
gh auth login
gh auth setup-git
```

An SSH key registered with GitHub also works, when it is loaded in `ssh-agent` and needs no passphrase prompt. On a machine with no GitHub SSH key, add the line below to your shell profile, so that Claude Code clones over HTTPS with the stored credential instead of trying SSH first:

```bash
export CLAUDE_CODE_PLUGIN_PREFER_HTTPS=1
```

To test the access the way Claude Code uses it, run the command below. It must print a commit hash and must not ask for a password:

```bash
GIT_TERMINAL_PROMPT=0 git ls-remote https://github.com/Dotfusion/engineering-docs-private.git
```

### Background updates need a stored credential

Background updates run when Claude Code starts, with no terminal to prompt in. A token in an environment variable, such as `GITHUB_TOKEN`, does not authenticate them on its own. The token has to reach git through a credential helper. `gh auth setup-git` installs one: it uses the token that `gh auth login` stored, or `GH_TOKEN` or `GITHUB_TOKEN` when one is set. A loaded SSH key works too.

When a background update cannot authenticate, it fails without a message and the plugin stays on the version it had. The skills keep working but stop updating, so run the test command above when an internal skill looks out of date.

`To confirm`: that the `autoUpdate` setting on the `dotfusion` marketplace also updates this plugin, whose source is a different repository than the marketplace.

## Check that every skill is installed

First confirm the plugin itself. In Terminal, run:

```bash
claude plugin list
```

`dotfusion-docs@dotfusion` and `dotfusion-docs-private@dotfusion` must both appear with `Status: ✔ enabled`.

Then list what each plugin loaded:

```bash
claude plugin details dotfusion-docs@dotfusion
claude plugin details dotfusion-docs-private@dotfusion
```

Each prints a `Skills` line that names every skill the plugin installs. In a Claude Code session, each skill also appears when you type `/dotfusion-docs:` or `/dotfusion-docs-private:`.

The private plugin prints `Skills (3)`, and all three must be there:

- `finish-the-install-agility`
- `finish-the-install-storyblok`
- `onboarding`

The public plugin prints `Skills (9)`, and all nine must be there:

- `accessibility`
- `engineering-standards`
- `playwright-best-practices`
- `playwright-cli`
- `pr-review`
- `project-docs`
- `project-readme`
- `react-best-practices`, whose `SKILL.md` names itself `vercel-react-best-practices`
- `writing-guidelines`

When a skill is added to or removed from `ai/skills/` in either repository, update these lists as part of the same change.

## Keep one copy of each skill

Install team skills only through the plugin. A copy of a skill in another place stops updating but keeps the same name, so it competes with the plugin version and Claude can follow the outdated copy without telling you. Copies end up in two places:

- **Your personal skills folder.** Run `ls ~/.claude/skills`. A folder named after a team skill is a copy. Move it out of the way rather than deleting it, so you can restore it if you need to. The commands below create a backup folder and move one copy into it:

```bash
mkdir -p ~/skills-backup
mv ~/.claude/skills/project-readme ~/skills-backup/
```

- **Skills uploaded to claude.ai.** Claude Code syncs them into `~/.claude/skills/synced/`, where a folder named after a team skill is a copy. Delete the upload in the skills list of your claude.ai settings. Do not delete the synced folder on disk: the next sync restores it.

Restart Claude Code after removing a copy, then repeat the check in [Check that every skill is installed](#check-that-every-skill-is-installed).

## How updates apply

Updates are fetched at startup. When a new version lands you'll see a prompt to run `/reload-plugins` to activate it without restarting. Because neither plugin declares a fixed `version`, every commit to the `main` branch of a plugin's repository counts as a new version of that plugin, so an update always pulls the latest.

## Using a skill

Skills trigger automatically when your request matches their description, or you can invoke one explicitly with `/dotfusion-docs:<skill-name>`. A skill from the private plugin uses its own prefix, `/dotfusion-docs-private:<skill-name>`. For example, the README skill runs when you ask Claude to document a repo, or via `/dotfusion-docs:project-readme`.

Start from `engineering-standards`: it is the single entry point that routes a task to the standard that governs it and names the non-negotiable rules. If you are new to the handbook itself, [start-here.md](../start-here.md) routes you by what you are trying to do. The `finish-the-install-agility` and `finish-the-install-storyblok` skills complete per-project setup right after cloning a boilerplate, and ship in the private plugin. See the [skills table](../README.md#what-the-skills-do) for what each one does.

## Authoring skills locally

To iterate without publishing, point Claude Code at your local checkout. The local copy wins for that session:

```text
claude --plugin-dir /path/to/engineering-docs
```

Edit `ai/skills/<name>/SKILL.md`, run `/reload-plugins` to reload, and commit and push when you're happy.

The three internal skills are edited in `Dotfusion/engineering-docs-private`, under the same `ai/skills/` path. A skill there cannot use `${CLAUDE_PLUGIN_ROOT}` to read a handbook document, because in that plugin the variable points at the private repository, which holds no handbook. It finds this plugin's folder with `claude plugin list --json` instead, as the `onboarding` skill does. `To confirm`: the command for loading that repository's skills from a local checkout, since it has no manifest of its own.

Do not add a folder named `agents/` at the repository root. The plugin's root is this whole repository, and Claude Code loads every Markdown file under a plugin's `agents/` folder as a subagent, whatever the manifest lists. That is why the handbook's agent files live in `ai/`.

## Troubleshooting

- **You have no team skills after signing in.** Run `claude plugin list`. If `dotfusion-docs@dotfusion` is missing, confirm you signed in with your Dotfusion account rather than a personal one, then quit Claude Code and start it again so the organization's settings apply. If it is still missing, follow [Install the plugin yourself](#install-the-plugin-yourself).
- **The skills do not appear.** Run `/plugin` and confirm `dotfusion` is listed under Marketplaces and `dotfusion-docs` is enabled. A marketplace added but not installed shows no skills.
- **The private plugin does not install or update.** Run the test command in [Access the private plugin needs](#access-the-private-plugin-needs). If it asks for a password or fails, your machine has no stored GitHub credential, or your account cannot read the private repository. Fix that, restart Claude Code, and run `/plugin install dotfusion-docs-private@dotfusion`.
- **A skill behaves like an older version, or appears twice.** A copy of it is installed outside the plugin. See [Keep one copy of each skill](#keep-one-copy-of-each-skill).
- **A skill does not trigger.** Invoke it explicitly as `/dotfusion-docs:<skill-name>`, or `/dotfusion-docs-private:<skill-name>` for an internal skill, to confirm it loaded. If the explicit call works and the automatic trigger does not, the skill's `description` does not match how you phrased the request, which is a bug worth reporting.
- **An update has not arrived.** Updates are fetched at startup, so restart Claude Code, then run `/reload-plugins`. If you installed the plugin yourself, confirm auto-update is on under `/plugin`, Marketplaces, `dotfusion`.
- **You are editing a skill and seeing the old version.** Start Claude Code with `claude --plugin-dir /path/to/engineering-docs` so your local checkout wins, and run `/reload-plugins` after each edit.

## Related

- [Developer onboarding](../process/developer-onboarding.md)
- [AGENTS.md](AGENTS.md)
- [Documentation standards](documentation-standards.md)
- [Documenting your work](../development/documenting-your-work.md)
- [Contributing](../CONTRIBUTING.md)
- [Boilerplates and templates](../engineering/boilerplates-and-templates.md)
