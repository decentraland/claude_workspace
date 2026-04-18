# New employee guide: Claude at Decentraland

Welcome. This is the 10-minute version of "how to use Claude here." Read this
before your first session.

---

## 1. Getting access

You don't sign up for Claude yourself — We assigns you a seat on the company
plan. If you don't have one, message #devops-infra and someone there will
either provision a seat or point you at the right person.

Once provisioned, you'll get an email invite, or you can log in via SSO
directly (see next section).

---

## 2. Logging in

1. Go to **claude.ai**.
2. Click **Continue with Google**.
3. Sign in with your `@decentraland.org` Google Workspace account.
4. If you land in a personal account instead of the company org, use the
   account switcher (bottom-left) and pick **Decentraland**.

**Do not use a personal Claude account for work.** Personal accounts run on
different terms — chats may be retained longer and privacy protections are
weaker. Company-seat accounts are on Commercial terms; your data isn't used
for training by default.

---

## 3. First-time setup (five minutes)

Once you're in, open **Settings** (bottom-left profile menu) and check:

- **Profile** — add your role; some skills use it for context.
- **Capabilities** — confirm these match what the admin enabled:
  - Web search: on
  - Code execution and file creation: on
  - Memory (if enabled org-wide): your choice
- **Skills** (Customize → Skills) — org-provisioned skills appear here with a
  team indicator. They're on by default; toggle individual ones off if you
  don't need them.
- **Connectors** — **don't connect your personal Gmail, Drive, or calendar.**
  Only connect approved company accounts. When in doubt, ask #devops-infra.

---

## 4. What NOT to paste into Claude

The Organization Preferences block this up automatically, but you should know
the rule anyway:

- **No credentials.** API keys, passwords, tokens, private keys, `.env` file
  contents, connection strings — none of it.
- **No personal contact info for other employees.** Personal phone numbers,
  home addresses, personal emails. Work email and work Slack handles are fine.
- **No customer PII** unless you have a specific business reason and the
  customer is aware. Redact first when you can.
- **No salary, performance reviews, or medical info.**

If you need to work with a file that contains any of the above, redact it
first. Claude's good at analyzing redacted data.

---

## 5. Picking a model

See [../MODEL_SELECTION.md](../MODEL_SELECTION.md) in this repo. TL;DR: start with Sonnet, reach for
Opus when the task is genuinely hard, reach for Haiku for speed on simple
tasks.

---

## 6. Core features you should know

**Chats** — a single conversation. Use a new chat per topic; don't let one
conversation become a 200-turn monster. Claude's quality degrades when the
context gets cluttered.

**Projects** — a shared workspace with its own system prompt, files, and
memory. Create one for ongoing work (e.g., "Q4 planning," "monorepo
refactor"). Anything you upload to a project is available in every chat in
that project.

**Artifacts** — when Claude generates a document, slide deck, spreadsheet,
diagram, or interactive widget, it appears in a side panel. You can edit it
in place and download it.

**Skills** — workflow playbooks. Org-provisioned skills (the ones with a
team indicator) encode how we do specific jobs at Decentraland. Claude
pulls them in automatically when relevant; you don't need to invoke them
explicitly.

**Web search** — Claude searches the web when the question depends on current
info. You don't need to tell it to search.

**File creation** — Claude can create Word docs, Excel files, PowerPoints,
PDFs, and more. Just ask.

**Claude Code** — a terminal-based coding assistant, installed separately
via npm. If you write code regularly, ask #devops-infra for setup help.

**Cowork** — a desktop app that runs longer agentic tasks on your machine
(file management, multi-step automations). Requires a separate download.

---

## 7. Writing good prompts

Three habits that get you 80% of the value:

1. **Give context up front.** "I'm writing a customer-facing release note for
   a mid-market SaaS audience. The feature is X. Keep it under 200 words."
   beats "Write a release note."
2. **Show, don't just tell.** Paste an example of the output style you want.
3. **Iterate, don't re-prompt.** If the first answer is close but not right,
   reply with "tighten the intro" or "swap the examples for B2B ones." Don't
   start a new chat.

---

## 8. When something goes wrong

- **Claude refused something reasonable** — rephrase with more context, or
  post in #devops-infra. Sometimes the Organization Preferences block a
  legitimate workflow; if so, that's a bug we want to fix.
- **Claude produced something subtly wrong** — it happens. Don't paste
  Claude's output directly into production code, legal docs, or customer
  communications without reviewing.
- **You hit a usage limit** — check whether you're using Opus when Sonnet
  would do. If you genuinely need more capacity, message #devops-infra.
- **You think data was mishandled** — stop, don't close the chat (we may
  need the transcript), and post in #devops-infra immediately.

---

## 9. Where to go next

- [../MODEL_SELECTION.md](../MODEL_SELECTION.md) — the cheatsheet for picking a model
- [../README.md](../README.md) — full repo overview and how to contribute skills
- [Claude Help Center](https://support.claude.com) — official docs
- #devops-infra — internal questions, tips, and horror stories

Welcome to the team.
