# Getting Started with Claude Code Skills (For Non-Developers)

**You do not need to be a developer to build powerful Claude skills. This guide will show you how.**

---

## Watch the Video First

[![Claude Code Skills for Non-Developers](https://img.youtube.com/vi/kZu1eC72bqk/maxresdefault.jpg)](https://youtu.be/kZu1eC72bqk?si=PE-i-U41_PUsXxjI)

**[Watch on YouTube](https://youtu.be/kZu1eC72bqk?si=PE-i-U41_PUsXxjI)** — Full walkthrough: what skills are, how to build them from scratch, 5 pro tips from Anthropic's internal playbook, and real examples for non-developers.

---

## Join the Community

Got questions? Want to share a skill you built? Come hang out with other Claude Code users.

**[claudecode.community](https://claudecode.community?utm_source=github&utm_medium=skills-guide&utm_campaign=jj)**

---

## Table of Contents

1. [What Is a Skill?](#what-is-a-skill)
2. [Why Skills Are a Big Deal](#why-skills-are-a-big-deal)
3. [Anthropic's Official Playbook (Thariq's Guide)](#anthropics-official-playbook)
4. [How Skills Actually Work](#how-skills-actually-work)
5. [The 5 Parts of a Great Skill](#the-5-parts-of-a-great-skill)
6. [Build Your First Skill (Step-by-Step)](#build-your-first-skill)
7. [The 9 Types of Skills (From Anthropic Internally)](#the-9-types-of-skills)
8. [Skill Ideas by Department](#skill-ideas-by-department)
9. [Pro Tips from Anthropic's Internal Playbook](#pro-tips)
10. [Where to Find Skills Others Have Built](#where-to-find-skills)
11. [Other Free Guides](#other-free-guides)
12. [Resources](#resources)

---

## What Is a Skill?

A skill is a saved set of instructions that teaches Claude how to do a specific job the way you want it done.

Think of it like training a new assistant. Instead of explaining your preferences from scratch every single time you ask for help, you write it down once in a skill file, and Claude remembers it forever.

**Without a skill:**
> "Write me a LinkedIn post. Keep it conversational. No bullet points. Under 200 words. End with a question. Here's the topic..."

**With a skill:**
> `/linkedin-post Here's the topic...`

One command. Every time. Exactly how you like it.

You invoke a skill by typing `/skill-name` in Claude Code. Claude runs your instructions without you having to repeat them.

> **Common misconception:** Skills are not "just markdown files." The most interesting part of skills is that they are folders that can include scripts, assets, data, and more that the agent can discover, explore, and use. A single text file is just the beginning.

---

## Why Skills Are a Big Deal

Most people use Claude like a fancy search engine. They type something, they get something back. They retype. They adjust. They copy/paste. Over and over.

Skills break that loop.

When you build a skill, you stop re-explaining your preferences. You stop losing your voice in the output. You stop spending 20 minutes prompting when the actual work should take 3.

Here is why this matters for non-developers specifically:

- **Your workflows are repeatable.** Most business tasks follow a pattern. Weekly reports. Proposal templates. Follow-up emails. Social posts. Skills automate the pattern.
- **Claude learns your standards.** Good examples, bad examples, tone guidelines, format rules. You write it once and Claude applies it every time.
- **You don't need to code anything.** A skill is a text file to start. If you can write instructions, you can build a skill.
- **Skills work across tools.** Skills follow the open [Agent Skills standard](https://agentskills.io), which means the skill you build today may work across Claude Code, Cursor, GitHub Copilot, and dozens of other tools.

---

## Anthropic's Official Playbook

Anthropic published their complete skills documentation here:

**[Claude Code Skills Documentation](https://code.claude.com/docs/en/skills)**

And Thariq (an engineer at Anthropic) published a detailed breakdown of how Anthropic's own team uses skills internally, with hundreds of skills in active use across the company:

**[Lessons from Building Claude Code: How We Use Skills](https://x.com/trq212/status/2033949937936085378)**

This is must-read content. The rest of this guide pulls heavily from it.

For a broader engineering perspective:

**[Claude Code: Best Practices for Agentic Coding](https://www.anthropic.com/engineering/claude-code-best-practices)**

---

## How Skills Actually Work

A skill lives in a folder inside Claude Code's skills directory. The folder has one required file called `SKILL.md`. Everything else is optional.

```
my-skill/
├── SKILL.md          ← Main instructions (required)
├── voice.md          ← Tone and style guidelines
├── examples/
│   ├── good.md       ← What great output looks like
│   └── bad.md        ← What to avoid
└── template.md       ← Output template for Claude to fill in
```

The `SKILL.md` file has two parts:

**1. Frontmatter** — a short block at the top that tells Claude when and how to use the skill

```yaml
---
name: linkedin-post
description: Write a LinkedIn post in JJ's voice. Use when creating LinkedIn content, writing social posts, or drafting updates for LinkedIn.
---
```

**2. Instructions** — the actual directions Claude follows when the skill runs

```markdown
When writing a LinkedIn post:

1. Open with a one-line hook. No greetings.
2. Use short paragraphs. One idea per paragraph.
3. No bullet points.
4. End with a question or open loop.
5. Under 200 words.
6. Voice: direct, conversational, specific. No corporate fluff.
```

Where you save the skill determines who can use it:

| Where to save | Path | Who can use it |
|---|---|---|
| Personal | `~/.claude/skills/skill-name/SKILL.md` | You, in any project |
| Project | `.claude/skills/skill-name/SKILL.md` | Anyone on the project |

For most non-developers, save skills to your personal folder so they work everywhere.

---

## The 5 Parts of a Great Skill

Every skill that consistently delivers great output has five things working together.

### 1. A Clear Name

Use lowercase letters and hyphens. Make it a verb-action: `write-proposal`, `summarize-meeting`, `reply-to-support-ticket`. This becomes your `/slash-command`.

### 2. A Specific Description

This is what Claude reads to decide when to use your skill automatically. The description is not a summary. It is a trigger. Write it for Claude, not for humans.

**Weak:** `Helps with writing`

**Strong:** `Write a LinkedIn post in JJ's casual-direct voice. Use when asked to write LinkedIn content, draft social posts, or create LinkedIn updates.`

The more specific, the more reliably Claude picks it up.

### 3. Step-by-Step Instructions

Don't assume Claude knows your preferences. Write out every requirement:

- Format rules (length, structure, headings, bullets vs. paragraphs)
- Voice and tone guidelines
- What to always include
- What to never do
- How to handle edge cases

### 4. A Gotchas Section

Thariq says this directly: the highest-signal content in any skill is the Gotchas section. These should come from real failures. Every time Claude misses something in your skill output, add it as a gotcha. Over time, this becomes the most valuable part of your skill.

### 5. Real Examples

One strong example output is worth ten paragraphs of instructions. Show Claude exactly what the finished product looks like. Create an `examples/` folder and drop in your best work.

---

## Build Your First Skill (Step-by-Step)

Let's build a simple skill that writes weekly team updates in your voice.

**Step 1: Open your terminal**

Don't worry. You only need one command.

```bash
mkdir -p ~/.claude/skills/weekly-update
```

This creates a folder called `weekly-update` in your personal skills directory.

**Step 2: Open the folder**

Navigate to `~/.claude/skills/weekly-update/` in Finder (Mac) or File Explorer (Windows).

**Step 3: Create a file called `SKILL.md`**

Open any text editor (TextEdit, Notepad, VS Code). Create a new file. Save it as `SKILL.md` inside the `weekly-update` folder.

**Step 4: Paste this template and customize it**

```markdown
---
name: weekly-update
description: Write a weekly team update email. Use when asked to write a team update, weekly status email, or team recap.
---

Write a weekly team update email based on the notes I provide.

FORMAT:
- Subject line at the top
- 3 sections: What we shipped, What's coming next, Blockers/needs
- Each section: 2-4 bullet points
- Total length: under 250 words
- Tone: clear and direct, not corporate

ALWAYS:
- Use plain language
- Be specific (real numbers, real project names)
- End with one clear ask if there are blockers

NEVER:
- Use filler phrases like "excited to share" or "hope this finds you well"
- Add unnecessary context
- Use more than 3 bullet points per section

GOTCHAS:
- Do not add a greeting line at the top
- Do not sign off with "Best" or "Thanks"
- Do not editorialize or add motivational commentary
```

**Step 5: Test it**

Open Claude Code. Type:

```
/weekly-update Here are my notes: [paste your notes]
```

**Step 6: Improve it**

After the first run, notice what's off. Update the instructions. Add a gotcha for anything Claude missed. Run it again. Repeat until the output matches what you'd write yourself.

---

## The 9 Types of Skills (From Anthropic Internally)

Thariq and the team at Anthropic cataloged all their internal skills and found they cluster into nine types. This is a useful framework for figuring out what skills to build for your own work.

Most non-developer roles will focus on types 4, 5, and 6. But understanding all nine helps you spot opportunities you might miss.

<details>
<summary><strong>1. Library & API Reference</strong> — "Help Claude use a specific tool correctly"</summary>

Skills that explain how to use a library, CLI, or SDK. These include reference code snippets and a list of gotchas to avoid.

**Developer examples:** billing library edge cases, internal CLI commands, design system guidelines

**Non-developer translation:** Think of this as a "how we do things here" skill. You might build a skill that teaches Claude your company's brand voice, your specific CRM workflow, or how your internal project naming conventions work.

</details>

<details>
<summary><strong>2. Product Verification</strong> — "Check that it actually worked"</summary>

Skills that test or verify that output is correct. Often paired with external tools.

**Developer examples:** running through a signup flow, testing checkout, verifying a CLI command

**Non-developer translation:** A skill that checks your published content against your brand guidelines, or verifies a client proposal has all required sections before you send it.

</details>

<details>
<summary><strong>3. Data Fetching & Analysis</strong> — "Go get data and make sense of it"</summary>

Skills that connect to data sources and know how to query and interpret them.

**Developer examples:** funnel queries, cohort comparisons, Grafana dashboards

**Non-developer translation:** A skill that pulls your weekly sales numbers from your CRM and formats them into a clean summary, or analyzes a spreadsheet you paste in.

</details>

<details>
<summary><strong>4. Business Process & Team Automation</strong> — "Turn a recurring workflow into one command"</summary>

Skills that automate repetitive multi-step workflows. These are the most accessible for non-developers and often the highest-value.

**Examples from Anthropic:** standup posts, ticket creation with proper schema, weekly recaps

**Non-developer examples:**
- `/weekly-update` — Turn bullet notes into a formatted team email
- `/meeting-recap` — Raw notes in, clean action items out
- `/client-update` — Structured project update for a specific client

</details>

<details>
<summary><strong>5. Code Scaffolding & Templates</strong> — "Generate the starting point"</summary>

Skills that produce a specific starting structure every time.

**Developer examples:** new service scaffolding, migration templates, new app with auth pre-wired

**Non-developer translation:** A skill that generates a first draft of any document in your exact format. Proposals. SOPs. Job descriptions. Onboarding plans. You define the structure once; Claude fills it in every time.

</details>

<details>
<summary><strong>6. Code Quality & Review</strong> — "Enforce standards and catch mistakes"</summary>

Skills that check work against a defined standard.

**Developer examples:** adversarial review, code style enforcement, testing practices

**Non-developer translation:** A skill that reviews a piece of writing against your brand voice guidelines. Or checks a contract summary for missing sections. Or runs your proposal against your win criteria before it goes out.

</details>

<details>
<summary><strong>7. CI/CD & Deployment</strong> — "Ship and monitor"</summary>

Skills that handle the process of publishing or deploying something.

**Developer examples:** monitoring a PR, deploying a service, cherry-picking to production

**Non-developer translation:** A skill that runs your full content publishing checklist before you hit post. Or sends a formatted Slack update to the right channel after a project milestone.

</details>

<details>
<summary><strong>8. Runbooks</strong> — "Here's what to do when something goes wrong"</summary>

Skills that take a symptom and walk through a structured investigation to produce a finding.

**Developer examples:** debugging a specific service, on-call alert response, log correlation

**Non-developer translation:** A skill that takes a negative customer review or support escalation and walks through a structured response process. Or a crisis comms skill that produces a response framework when something goes wrong publicly.

</details>

<details>
<summary><strong>9. Infrastructure Operations</strong> — "Routine maintenance with guardrails"</summary>

Skills that handle maintenance tasks, especially ones with risk.

**Developer examples:** orphan resource cleanup, dependency management, cost investigation

**Non-developer translation:** A skill that audits your CRM for stale deals and flags them for review. Or reviews your content library for outdated posts that need refreshing.

</details>

---

## Skill Ideas by Department

<details>
<summary><strong>Marketing</strong></summary>

- **`/linkedin-post`** — Write LinkedIn posts in your brand voice with your preferred format
- **`/email-campaign`** — Draft email sequences for campaigns with subject lines and CTAs
- **`/blog-draft`** — Generate a blog post outline and first draft from a topic or brief
- **`/social-caption`** — Write Instagram/X captions from a topic or image description
- **`/content-brief`** — Build a full content brief from a keyword or topic idea
- **`/repurpose-content`** — Turn a blog post into a thread, email, and social post
- **`/ad-copy`** — Write headline and body ad variations for testing
- **`/press-release`** — Draft a press release from bullet point facts
- **`/brand-review`** — Check a piece of content against your brand voice guidelines

</details>

<details>
<summary><strong>Sales</strong></summary>

- **`/cold-outreach`** — Write personalized cold emails given a prospect's name, company, and one fact
- **`/follow-up`** — Draft follow-up emails after calls with next steps and soft CTA
- **`/proposal`** — Build a client proposal from a discovery call summary
- **`/objection-response`** — Draft replies to common sales objections (price, timing, competitor)
- **`/discovery-prep`** — Build a discovery call prep sheet from a company name or LinkedIn URL
- **`/deal-summary`** — Write a one-page deal summary for internal stakeholders
- **`/win-loss-summary`** — Summarize a won or lost deal with key factors and lessons

</details>

<details>
<summary><strong>Customer Support</strong></summary>

- **`/ticket-reply`** — Draft a support reply from a customer message and issue type
- **`/escalation-summary`** — Write an escalation summary for a manager or engineering team
- **`/refund-response`** — Draft a refund request reply with your team's standard policy
- **`/faq-draft`** — Turn a messy support ticket thread into a clean FAQ entry
- **`/support-report`** — Generate a weekly support summary from a list of tickets
- **`/knowledge-base-article`** — Write a help center article from internal notes or a ticket thread

</details>

<details>
<summary><strong>Operations & Leadership</strong></summary>

- **`/meeting-recap`** — Turn raw meeting notes into a clean recap with decisions and action items
- **`/weekly-update`** — Write a team status email from bullet point notes
- **`/okr-review`** — Summarize OKR progress from data and notes
- **`/hiring-brief`** — Write a job description from a role brief and team context
- **`/performance-review`** — Draft a structured performance review from notes and examples
- **`/board-update`** — Write a concise board update from key metrics and initiatives
- **`/project-brief`** — Turn a rough idea into a scoped project brief with goals and constraints

</details>

<details>
<summary><strong>Finance & Legal (Light Use)</strong></summary>

- **`/budget-summary`** — Summarize a budget sheet into a plain-language executive summary
- **`/contract-summary`** — Pull out key terms and flags from a contract (review, not legal advice)
- **`/invoice-email`** — Write invoice follow-up emails at different stages (friendly, firm, final)
- **`/expense-narrative`** — Write an expense justification narrative from a list of costs

</details>

<details>
<summary><strong>HR & People Ops</strong></summary>

- **`/offer-letter-draft`** — Draft an offer letter from role, comp, and start date inputs
- **`/onboarding-plan`** — Build a 30/60/90 day onboarding plan from role and team context
- **`/feedback-request`** — Write a 360 feedback request email for a specific employee
- **`/policy-summary`** — Summarize a HR policy document in plain English

</details>

<details>
<summary><strong>Executive Assistants & Chiefs of Staff</strong></summary>

- **`/exec-brief`** — Write a one-page brief for an executive on a meeting, topic, or person
- **`/agenda`** — Build a structured meeting agenda from a topic list and time block
- **`/action-items`** — Extract action items from meeting notes with owner and due date
- **`/delegate-task`** — Write a clear task delegation message with context and expectations
- **`/travel-brief`** — Build a travel brief with key logistics, contacts, and talking points

</details>

---

## Pro Tips from Anthropic's Internal Playbook

These come directly from Thariq's post about how Anthropic's own team builds and uses skills in production.

**1. Build skills as folders, not single files**

A single `SKILL.md` file works fine to start. But when your skill gets complex, split the content across multiple files. Keep `SKILL.md` as the overview and pointer. Put detailed instructions, examples, templates, and reference material in separate files. Claude reads them when needed and skips them when not. Better focus, less token waste, more accurate output.

```
my-skill/
├── SKILL.md           ← Overview + pointers to other files
├── voice.md           ← Your tone guidelines
├── examples/
│   ├── good.md        ← Strong example output
│   └── bad.md         ← Common mistakes to avoid
└── template.md        ← Output format for Claude to fill in
```

**2. The description field is for Claude, not for humans**

When Claude Code starts a session, it scans skill descriptions to decide which skills apply to the current request. That means the description is a trigger, not a summary. Write it the way a person would naturally ask for the thing.

> `Use when writing LinkedIn posts, drafting social content, creating professional updates for LinkedIn.`

**3. Build a Gotchas section and keep updating it**

The highest-signal content in any skill is the Gotchas section. Start with what you know. Every time Claude misses something, add it. Over time, this section becomes the most valuable part of the skill because it captures real failure patterns, not hypothetical ones.

**4. Give Claude setup context when the skill needs it**

Some skills need information before they can run. Rather than assuming, build a config step into your skill. For example, a standup-post skill might ask which Slack channel to use the first time, then save that in a `config.json` file in the skill folder. After that, it runs without asking.

**5. Use `disable-model-invocation: true` for high-stakes workflows**

If your skill sends messages, publishes content, or takes real-world actions, you don't want Claude triggering it automatically. Add this to your frontmatter and the skill will only run when you type the command manually.

```yaml
---
name: send-newsletter
disable-model-invocation: true
---
```

**6. Store scripts and give Claude code to work with**

One of the most powerful things you can give Claude is runnable code. If you have a data source you pull from regularly, putting a helper script in your skill folder means Claude can compose with it instead of rebuilding the logic every time. This is more advanced, but worth knowing as you grow.

**7. Skills can have memory**

You can store data inside your skill directory. A standup-post skill, for example, might keep a log of every standup it has ever written. The next time you run it, Claude reads the history and can see what changed since yesterday. Simple but powerful.

**8. Avoid over-specifying**

Because skills are reused across many different situations, being too rigid in your instructions can backfire. Give Claude the information it needs. Give it your standards. But leave room for it to adapt to the specific situation it is in.

**9. Keep `SKILL.md` under 500 lines**

Move anything beyond the core instructions into supporting files. Focused input produces focused output.

---

## Where to Find Skills Others Have Built

You don't have to start from scratch. These are the best places to find skills you can use today.

| Resource | What's There |
|---|---|
| [github.com/anthropics/skills](https://github.com/anthropics/skills) | Official example skills from Anthropic |
| [agentskills.io](https://agentskills.io) | The open Agent Skills standard and community |
| [claudecode.community](https://claudecode.community?utm_source=github&utm_medium=skills-guide&utm_campaign=jj) | Real users sharing skills they have built |
| [github.com/JJenglert1](https://github.com/JJenglert1) | JJ's skills and guides |
| GitHub search: `SKILL.md` | Browse real skills people have published publicly |

**How to install a skill someone else built:**

1. Download or copy the skill folder
2. Drop it into `~/.claude/skills/` for personal use, or `.claude/skills/` inside a project folder
3. Open Claude Code and type `/skill-name` to test it
4. Adjust the instructions to match your own voice and standards

Every skill you find is a template. Use it as a starting point and make it yours.

---

## Other Free Guides

**[Getting Started with Claude Cowork](https://github.com/JJenglert1/getting-started-with-claude-cowork)**
The companion guide to this one. Covers Claude Cowork setup from scratch: global instructions, Google Calendar, Gmail, Slack, folder organization, and automations. If you're new to Claude Cowork, start here.

**[github.com/JJenglert1](https://github.com/JJenglert1)**
All of JJ's free guides, templates, and skills in one place.

---

## Resources

| Resource | Link |
|---|---|
| This Video on YouTube | [youtu.be/kZu1eC72bqk](https://youtu.be/kZu1eC72bqk?si=PE-i-U41_PUsXxjI) |
| Claude Code Skills Documentation | [code.claude.com/docs/en/skills](https://code.claude.com/docs/en/skills) |
| Thariq's Internal Skills Playbook | [x.com/trq212/status/2033949937936085378](https://x.com/trq212/status/2033949937936085378) |
| Claude Code Best Practices (Anthropic) | [anthropic.com/engineering/claude-code-best-practices](https://www.anthropic.com/engineering/claude-code-best-practices) |
| Agent Skills Open Standard | [agentskills.io](https://agentskills.io) |
| Anthropic Official Skills Examples | [github.com/anthropics/skills](https://github.com/anthropics/skills) |
| Claude Code Community | [claudecode.community](https://claudecode.community?utm_source=github&utm_medium=skills-guide&utm_campaign=jj) |
| JJ's YouTube Channel | [youtube.com/@JJEnglert](https://www.youtube.com/@JJEnglert) |
| All of JJ's Free Guides | [github.com/JJenglert1](https://github.com/JJenglert1) |
| Getting Started with Claude Cowork | [github.com/JJenglert1/getting-started-with-claude-cowork](https://github.com/JJenglert1/getting-started-with-claude-cowork) |

---

*Built by JJ Englert. If this helped you, share it with someone who keeps re-explaining their preferences to Claude.*
