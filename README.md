<p align="center">
  <img src="https://raw.githubusercontent.com/decentraland/documentation/main/static/images/logo.svg" alt="Decentraland" height="72" />
  &nbsp;&nbsp;&nbsp;×&nbsp;&nbsp;&nbsp;
  <img src="https://raw.githubusercontent.com/anthropics/anthropic-sdk-typescript/main/.github/logo.svg" alt="Claude" height="72" />
</p>

# Claude at Decentraland

This repo is the source of truth for how we use Claude at Decentraland. It holds:

- The **setup guide** for anyone getting a Claude seat
- Our **Organization Preferences** text — the always-on rules Claude follows on every message
- The **model selection** cheatsheet (Opus / Sonnet / Haiku)
- A **skill template** and the set of org-provisioned **Skills** we ship
- A contribution flow so **anyone** (including contributors outside the GitHub org) can propose a new skill

The readable docs live here. The actual deployment happens in Claude's admin settings — an admin turns this repo's contents into live behavior by pasting the preferences into Organization settings and uploading skills as `.zip` files.

> **Plan requirement:** Organization Preferences and org-provisioned Skills require a Claude Team or Enterprise plan. If you're on individual Pro accounts, talk to IT about upgrading before rolling this out.

---

## Repo structure

```
.
├── README.md                         # You are here
├── ORG_PREFERENCES.md                # The 3,000-char block an admin pastes into Claude
├── MODEL_SELECTION.md                # Cheatsheet: when to use Opus / Sonnet / Haiku
├── onboarding/
│   └── new-employee-guide.md         # First-day reading for anyone getting a seat
└── skills/
    └── _template/
        └── SKILL.md                  # Copy this when authoring a new skill
```

As skills ship, they'll land in `skills/<skill-name>/SKILL.md` alongside `_template/`.

---

## Quick start

### If you're a new employee
1. Read [onboarding/new-employee-guide.md](onboarding/new-employee-guide.md).
2. Read [MODEL_SELECTION.md](MODEL_SELECTION.md).
3. Never paste real credentials, personal employee contact info, or customer PII into Claude. The Organization Preferences back this up, but treat it as defense-in-depth, not a force field.

### If you're an admin rolling this out
See [For admins: how to deploy](#for-admins-how-to-deploy) below.

### If you want to propose a new skill
See [Contributing a skill](#contributing-a-skill) below. External contributors welcome.

---

## Contributing a skill

Skills are workflow playbooks — one narrow job, done well. Anyone can propose one, whether or not you're in the Decentraland GitHub org.

### If you're in the Decentraland GitHub org
1. Create a branch off `main`.
2. Copy `skills/_template/` to `skills/<your-skill-name>/`.
3. Fill in `SKILL.md`. Keep it narrow — if you find yourself writing "…and also…", split it into two skills.
4. Open a PR and request review. Any engineer can review — both for security (PII, credentials, external APIs) and domain correctness. If you don't know who to tag, post the PR link in #devops-infra and someone will pick it up.

### If you're outside the Decentraland GitHub org
1. Fork `decentraland/claude-workspace` on GitHub.
2. In your fork, copy `skills/_template/` to `skills/<your-skill-name>/` and fill in `SKILL.md`.
3. Open a PR from your fork back to `decentraland/claude-workspace:main`.
4. In the PR description, introduce yourself briefly (who you are, which team/project you're contributing for) so reviewers have context.
5. If you can't request reviewers directly, post the PR link in #devops-infra.

### Review & deploy
- Any engineer can review. Checks: scope is narrow, trigger phrases in `description:` are concrete, data-handling notes match org preferences, no secrets in examples.
- On merge, an admin packages and deploys (see below). The skill goes live org-wide.

**Do not bypass this flow** by uploading a personal skill and then using "share with organization." Peer-to-org sharing has no approval step — it's a governance gap we don't want.

---

## For admins: how to deploy

### Organization Preferences

1. Open [ORG_PREFERENCES.md](ORG_PREFERENCES.md).
2. Copy everything between the `<!-- BEGIN -->` and `<!-- END -->` markers.
3. Go to **Organization settings → Organization and access → Organization preferences** in Claude.
4. Paste and save. Changes can take up to an hour to propagate.

### Skills

1. `cd skills/<your-skill-name> && zip -r ../<your-skill-name>.zip .`
2. Go to **Organization settings → Skills** in Claude.
3. Confirm **Code execution and file creation** and **Skills** are both toggled on.
4. Click **+ Add** and upload the `.zip`.
5. The skill is enabled by default for all users.

### Recommended admin settings
- **Skill sharing (peer-to-peer):** your call.
- **Share with organization (peer-to-org):** **off**. Route all org-wide skills through this repo.

---

## Links

- [Set organization preferences (Claude docs)](https://support.claude.com/en/articles/14546867-set-organization-preferences)
- [Provision and manage Skills for your organization (Claude docs)](https://support.claude.com/en/articles/13119606-provision-and-manage-skills-for-your-organization)
- [Skills for enterprise (Claude API docs)](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/enterprise)
- Internal: #devops-infra (Slack) for questions
