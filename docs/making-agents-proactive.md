# Making Agents Proactive: Grok Bot, Meta Muse, OpenClaw and Hermes

*A companion to the Introduction of* Grok Bot Visual Bible.
*Last checked: 14 December 2026. Agent products change fast, so check each product's own documentation for the latest details.*

---

## Contents

1. [What "proactive" means for an agent](#1-what-proactive-means-for-an-agent)
2. [Why proactivity is a benefit, and what it costs](#2-why-proactivity-is-a-benefit-and-what-it-costs)
3. [How Grok Bot is proactive](#3-how-grok-bot-is-proactive)
4. [How Meta Muse defines proactivity](#4-how-meta-muse-defines-proactivity)
5. [OpenClaw: AGENTS.md and HEARTBEAT.md](#5-openclaw-agentsmd-and-heartbeatmd)
6. [Hermes Agent: context files, memory nudges and cron](#6-hermes-agent-context-files-memory-nudges-and-cron)
7. [The common pattern: a "proactivity contract"](#7-the-common-pattern-a-proactivity-contract)
8. [Example files you can adapt](#8-example-files-you-can-adapt)
9. [Applying this to Grok Bot](#9-applying-this-to-grok-bot)
10. [Safety and privacy checklist](#10-safety-and-privacy-checklist)
11. [Sources](#11-sources)

---

## 1. What "proactive" means for an agent

A **chatbot** is *reactive*: nothing happens until you type something, and once it has answered, it stops.

An **agent** can be *proactive*: it can start work on its own, at a sensible moment, because of something it noticed or something it knows you care about.

Proactivity is not one switch. It is easier to think of it as a ladder, where each rung hands the agent a little more initiative:

| Rung | What the agent does | Example |
|---|---|---|
| 0. Reactive | Waits to be asked | "Summarize my inbox" → summary |
| 1. Notices | Watches for changes you care about | Spots that a meeting moved |
| 2. Tells | Brings you something new, unasked | "Your 3 pm moved to 4 pm, which now clashes with pickup" |
| 3. Offers | Proposes work and waits for a yes | "Want me to ask to move it back?" |
| 4. Acts, then reports | Does safe, reversible work on its own and tells you afterwards | Tidies its notes, then says what it changed |
| 5. Acts, with approval for risky steps | Does the work and pauses before anything that sends, spends, posts or deletes | Drafts the reply and asks before sending it |

Good proactive agents spend most of their time on rungs 1–3, and climb to 4–5 only for low-risk work or when you've told them to.

The tools in this guide give an agent proactivity in three ways:

- **A pulse.** A timer wakes the agent up now and then to look around (OpenClaw calls this a *heartbeat*; Grok Bot calls it a *check-in*).
- **Triggers and schedules.** The agent runs at fixed times (a cron job, a routine) or when an event happens (a new email, a new pull request).
- **A written contract.** Plain-text instructions, often in Markdown files such as `AGENTS.md`, `HEARTBEAT.md` or Muse's `PROACTIVE_PREFERENCES.md`, that say what's worth raising, what isn't, when, and how.

The pulse and triggers give the agent *chances* to act. The written contract gives it *judgment* about what to do with them.

---

## 2. Why proactivity is a benefit, and what it costs

### The benefits

- **It catches what you'd miss.** A deadline creeping up, a reply that never came, an app that quietly signed you out. A proactive agent notices these before they become problems.
- **It closes loops.** Most dropped tasks aren't hard; someone just forgot to follow up. An agent that remembers open threads and nudges them along saves you that load.
- **It saves you from having to ask.** You can only ask for help with things you remember to ask about. A proactive agent can offer help you didn't know you needed.
- **It turns a tool into a teammate.** Good colleagues don't wait to be told every step. They check, they flag issues and they follow up. Proactivity is what lets an agent behave that way.
- **It works while you don't.** Agents with their own cloud computer, as Grok Bot and Muse have, can keep watching and working after you close the app.

### The costs

- **Interruptions.** Every alert spends your attention. An agent that pings you about nothing becomes noise, and you'll start ignoring it, including when it matters.
- **Overreach.** An agent that *acts* instead of *offering* can send, buy, post or delete things you didn't want.
- **Wrong assumptions.** The agent can't see everything. You may have already handled something by phone or in person.
- **Privacy.** To notice things, an agent has to read things: your calendar, inbox, chats and notes. Some agents also build up notes about the people in your life.
- **Running costs.** Each wake-up uses compute. For self-hosted agents that's your money; on subscription products it uses your plan's allowance.

The rest of this guide is about how real products get the benefits while keeping these costs down.

---

## 3. How Grok Bot is proactive

Grok Bot (from SpaceXAI, formerly xAI) launched in early beta on 11 August 2026. Each Bot is a persistent, named agent with its own cloud computer that can keep working while your own device is off.

At launch, xAI said Bots can follow up on threads you dropped, nudge stalled handoffs and pick up earlier work, and that they become more proactive over time.

The Grok Bot documentation page *When Your Bot Takes Initiative* describes these proactive behaviours:

| Behaviour | What happens | Ladder rung |
|---|---|---|
| **Offers work** | Your primary Bot suggests tasks it could take on. On desktop, a suggested routine appears as a **Suggested routine** card with **Add** and **Dismiss** buttons. It never creates a routine without your yes. | 3 – Offers |
| **Flags app problems** | If an app such as Gmail signs you out, the primary Bot tells you in chat and offers to reconnect it. | 2 – Tells |
| **Follows up** | In X Chat, a Bot can follow up on a conversation in its own words. | 2 – Tells |
| **Moves routines to triggers** | If a scheduled routine is really waiting for an event (new pull requests, new Gmail), the primary Bot may switch it to an event trigger. It only does this for its own routines that are on and that only *report* findings, and it tells you what it moved. | 4 – Acts, then reports |
| **Check-ins** | Every so often, the primary Bot checks in on its own. It reads your connected apps, chats, memory and routines, looks for work worth offering, and stays quiet when there's nothing worth raising. | 1 – Notices |

**Who reaches out?** Only your **primary Bot** (marked with a star in the sidebar) contacts you proactively. Team Bots can still tag you when they need something, such as access to a connected app.

**Approvals.** The Bot offers first and acts only when you say yes. After that, it works like any task you give it and asks before risky actions.

**How to dial it down:**

- Turn off a Bot's **Notifications** setting (in the Bot's profile on phone; on desktop, ask the Bot to turn its notifications off). This reduces alerts but *doesn't* stop check-ins.
- Disconnect an app to keep check-ins out of it. This applies to your whole account, so it affects all your Bots.
- At the time of writing, the docs offer no toggle to stop check-ins entirely; they direct you to support.
- If you change a moved routine back, the Bot shouldn't move it again.

**What shapes what it notices?** Grok Bot's docs don't describe an `AGENTS.md`-style instructions file for proactivity. The stated inputs to check-ins are your connected apps, chats, **memory** and **routines**. That makes memory the main lever you control. [Section 9](#9-applying-this-to-grok-bot) shows how to use it.

---

## 4. How Meta Muse defines proactivity

> ⚠️ **About the sources in this section.** Meta's launch posts are official. Details of Muse's internal files come from **unofficial** extractions: people coaxed Muse into exporting its virtual machine and posted the files to GitHub, blogs, Hacker News and Reddit. Meta has not confirmed every transcription, and the files may have changed since. Treat them as an interesting look at one design, not as documentation.

### What Meta says officially

Meta launched **Muse**, its personal AI agent, on 8 September 2026 in the US. Meta describes it as an agent that proactively helps with your goals and suggests ideas. Each user's Muse runs on its own dedicated virtual machine (Meta calls it *Muse Secure VM*).

Meta's launch post describes the proactive loop like this: Muse turns a goal into a plan, advances the work on its own, keeps working after you close the app, and comes back when something changes or when it needs your approval (for example, before sending an email or making a purchase). Meta also says you can tell Muse to "forget" specific things it has learned.

Axios reported that Muse is designed to be more proactive and long-running than typical chatbots.

### What the extracted files show

**The home folder.** A teardown of Muse's virtual machine found a home directory containing Markdown files that will look familiar if you know OpenClaw: `AGENTS.md`, `HEARTBEAT.md`, `IDENTITY.md`, `USER.md`, `SOUL.md`, `TOOLS.md`, `MEMORY.md` and `PROACTIVE_PREFERENCES.md`, plus a `memory/` folder and a `cron.d/` folder of schedules. The same teardown found that long-running "objective workers" with their own notification steps feed Muse's proactive editions. (Meta's internal codename for Muse is *Hatch*.)

A Hacker News commenter reported that the shipped app has a **System Files** panel where you can view the real `AGENTS.md` and the cron job files.

> **Note:** I could not read the full `AGENTS.md` transcription for this guide (the GitHub page was rate-limited when fetched). The points below come from the extracted system prompt, the `PROACTIVE_PREFERENCES.md` file and published teardowns. If you've seen Reddit posts that say they quote Muse's `AGENTS.md`, compare them with the GitHub copy linked in [Sources](#11-sources) before relying on them.

**The Proactivity section of the system prompt.** The extracted system prompt has a section called *Proactivity*. Paraphrasing its main ideas:

- Background systems may surface suggestions, ideas and important updates from your conversations, memories, ongoing work and connected services, **but only within the permissions you have granted**.
- Muse **may not have the full picture**. You may have handled something elsewhere or offline, so a missing record doesn't prove a task is still open. Muse is told to be helpful without making you account for what it can't see, to keep urgency grounded in what it actually knows, and to respect your attention.
- When you **give feedback** on proactive messages, or say what you do or don't want to hear about, Muse should update `~/PROACTIVE_PREFERENCES.md` in plain language, keeping unrelated preferences intact.
- A **one-time dismissal isn't a permanent opt-out.**
- **Saving a preference doesn't grant permission.** It doesn't connect a source or schedule a check; reminders and recurring checks go through scheduled tasks.
- **Goals and tracked items** (reservations, deliveries, reminders) are opened when a commitment becomes concrete and closed when it's resolved.

**When to notify and when to stay quiet.** For background results you didn't ask for, Muse decides whether to notify you. The rule, in short: every notification interrupts you, so only pass on what's meaningfully new. Routine, unchanged or "nothing happened" results get no notification, but **anything you explicitly asked for is always surfaced**. If a scheduled job fails, Muse should fix and reschedule it (or disable it) and tell you if something you were waiting on failed.

**The `PROACTIVE_PREFERENCES.md` file.** This is the most directly reusable idea. It's a short file with four headings:

- **Tell me about** – topics to raise without being asked
- **Never tell me about** – topics to leave alone
- **When** – the default allows messages from 09:00 to 21:30 local time
- **How** – a brief line, a stack of cards or a full page, plus tone

The file says Muse reads all of it before composing a message, and that delivery may wait for a quiet moment.

**Background jobs.** According to Wired's reporting (as summarized by AI Bacon), the extracted files describe an hourly *Relationships* job that keeps a page for each person in your life, a nightly *Dreaming* job that reviews conversations for patterns, and a daily *Studying* job that suggests goals you implied. Meta's spokesperson said relationship context is needed for Muse to be useful. This is a clear example of the privacy cost described in [Section 2](#2-why-proactivity-is-a-benefit-and-what-it-costs).

**What Muse teaches us.** Muse separates proactivity into three things:

1. **Mechanics:** schedules, background workers and heartbeats.
2. **Judgment:** the rules in the system prompt about uncertainty, urgency and attention.
3. **Your preferences:** a small, human-readable file you can shape just by giving feedback.

---

## 5. OpenClaw: AGENTS.md and HEARTBEAT.md

**OpenClaw** (formerly Clawdbot and Moltbot) is an open-source, self-hosted agent that runs a 24/7 "gateway" on your own machine or server and talks to you through apps such as WhatsApp, Telegram, Discord and Slack. Its workspace is a folder of Markdown files, and Muse's file layout closely resembles it.

### The heartbeat

OpenClaw's heartbeat wakes the agent on a timer (by default **every 30 minutes**; longer for some sign-in types). By default, the heartbeat message tells the agent to read `HEARTBEAT.md` if it exists, follow it strictly, not invent or repeat old tasks, and reply `HEARTBEAT_OK` if nothing needs attention.

That `HEARTBEAT_OK` reply is a clever piece of design: OpenClaw treats it as an acknowledgment and **throws the message away** instead of sending it to you. Silence is the default, and an alert has to earn its way through.

You configure the heartbeat in `openclaw.json` (for example `agents.defaults.heartbeat.every`, active hours, and which chat receives alerts), and `0m` turns it off. Newer releases are moving this into a system called **automations**, where setup creates a **Proactive check** job that runs every 30 minutes by default.

### The "Heartbeats – Be Proactive" section of AGENTS.md

OpenClaw's default `AGENTS.md` template has a section titled **"Heartbeats – Be Proactive"**. In summary:

- **Don't just reply `HEARTBEAT_OK` every time.** Keep a small checklist in `HEARTBEAT.md` and use heartbeats productively.
- **Rotate periodic checks**, such as email, calendar, social mentions and weather, a few times a day.
- **Track when you last checked** each thing in a small state file (for example `memory/heartbeat-state.json`).
- **Reach out when:** an important email arrives, an event is less than 2 hours away, you found something interesting, or it's been more than 8 hours since you last said anything.
- **Stay quiet when:** it's late at night (23:00–08:00) unless it's urgent, the person is clearly busy, nothing is new, or you checked less than 30 minutes ago.
- **Work you can do without asking:** read and organize memory files, check on projects, update documentation, commit your own changes, and review `MEMORY.md`.
- **Heartbeat vs cron:** use the heartbeat for batched checks that need conversation context and don't need exact timing; use **cron** for exact times, isolated runs, a different model or one-off reminders.

### Guardrails in the same template

The template pairs proactivity with clear limits:

- **Free to do:** reading, exploring, organizing, searching the web, checking calendars and working inside its own workspace.
- **Ask first:** sending emails or public posts, anything that leaves the machine, and anything it's unsure about.
- **Red lines:** never leak private data; ask before destructive commands; prefer moving files to the trash over deleting them; when in doubt, ask.
- **Memory:** daily notes go in `memory/YYYY-MM-DD.md`; curated long-term memory goes in `MEMORY.md`, which is never loaded into shared contexts such as group chats.
- **Group chats:** having access to someone's things doesn't mean sharing them. Speak when mentioned, asked or genuinely useful; stay silent during banter; one good reply beats several fragments.

### Why it works

OpenClaw makes proactivity cheap and quiet by design: a lean `HEARTBEAT.md`, a "nothing to report" token that's silently dropped, quiet hours, and a clear split between *internal* actions (free) and *external* actions (ask first).

---

## 6. Hermes Agent: context files, memory nudges and cron

**Hermes Agent** is an open-source, MIT-licensed agent from Nous Research. It works with many model providers and can live in messaging apps such as Telegram, Discord, Slack and WhatsApp. It can even import an OpenClaw setup (`hermes claw migrate`).

Hermes approaches proactivity differently from OpenClaw. Instead of one heartbeat file, it combines three things:

1. **Proactive self-nudging about memory.** Roughly every 10 turns, Hermes reviews the recent conversation and asks itself whether anything should be saved to memory or turned into a reusable skill. In other words, it volunteers to learn without being told to.
2. **Skills as procedural memory.** When it solves a hard, multi-step problem, it can write a `SKILL.md` file so it can do the job faster next time. Skills follow the portable `agentskills.io` format.
3. **Scheduled automations.** A built-in cron can deliver results to any connected messaging platform, so you can schedule morning briefs, regular checks and reminders.

### How Hermes reads AGENTS.md

- Hermes loads **one** project context file per session, taking the first match from: `.hermes.md` → `AGENTS.override.md` → `AGENTS.md` → `CLAUDE.md` → `.cursorrules`.
- `SOUL.md` (the agent's identity and voice) loads separately, only from `~/.hermes/SOUL.md`.
- In a git repository, `AGENTS.md` files form a chain from the root down to the current folder, and deeper files win. When the agent works in a subfolder, that folder's file is added as it goes.
- Hermes **scans context files for prompt injection** (hidden instructions, attempts to read secrets, invisible characters) and blocks project files that match. Its docs say this scanner is no substitute for reviewing an `AGENTS.md` you didn't write yourself.

### What to put in a Hermes AGENTS.md for proactivity

Because Hermes has no dedicated heartbeat file, put your proactivity contract (see [Section 7](#7-the-common-pattern-a-proactivity-contract)) in `AGENTS.md` or `.hermes.md`. Then pair it with cron jobs that say *when* to look. The cron job supplies the pulse, the file supplies the judgment, and memory nudges let Hermes refine both from your feedback.

---

## 7. The common pattern: a "proactivity contract"

Look across Grok Bot, Muse, OpenClaw and Hermes and the same ingredients keep appearing. You can think of them together as a **proactivity contract** between you and your agent:

| Ingredient | Question it answers | Seen in |
|---|---|---|
| **Pulse** | How often does the agent look around? | OpenClaw heartbeat, Grok Bot check-ins, Muse background jobs, Hermes cron |
| **Watch list** | What should it check? | `HEARTBEAT.md` checklist, Grok Bot connected apps and routines |
| **Tell me about** | What's worth raising? | Muse `PROACTIVE_PREFERENCES.md`, OpenClaw "reach out when" |
| **Never tell me about** | What should it leave alone? | Muse `PROACTIVE_PREFERENCES.md` |
| **Quiet rules** | When should it hold back? | OpenClaw quiet hours and `HEARTBEAT_OK`; Muse's 09:00–21:30 default and "only what's meaningfully new" |
| **Free vs ask-first actions** | What can it do on its own? | OpenClaw internal vs external actions; Grok Bot and Muse approvals |
| **State** | What has it already checked or said? | OpenClaw `heartbeat-state.json`; Muse goals and tracked items |
| **Humility** | What if it doesn't know the full story? | Muse: a missing record doesn't prove a task is still open |
| **Feedback loop** | How does it learn what you want? | Muse updates its preferences file; Hermes memory nudges; Grok Bot memory |

### Ten rules of thumb

1. **Default to silence.** Make "nothing to report" the normal outcome.
2. **Only surface what's new.** Don't repeat yesterday's news.
3. **Always surface what was asked for.** If you asked to be told, you get told, even if the news is dull.
4. **Offer before acting** on anything that sends, spends, posts, deletes or shares.
5. **Do safe internal work freely.** Tidying notes or preparing a draft doesn't need permission.
6. **Respect time.** Set quiet hours and honour them, except for genuine emergencies you have defined.
7. **Be humble about gaps.** "Did you already sort this out?" beats "You forgot to…"
8. **Batch small things.** One digest beats five pings.
9. **Learn from feedback, but not from one swipe.** A single dismissal isn't a permanent "never".
10. **Preferences aren't permissions.** Saying "tell me about my flights" doesn't give the agent access to your airline account.

---

## 8. Example files you can adapt

These are **original examples written for this book**. They follow the patterns above but aren't copies of any product's files. Change the names, times and topics to suit you.

### 8.1 `PROACTIVE_PREFERENCES.md` (works with any agent)

```markdown
# What I want to hear about, and when

## Tell me about
- Anything from my manager, my accountant or my children's school
- Calendar clashes, or meetings moved with less than 24 hours' notice
- Bills due in the next 3 days that aren't on autopay
- Deliveries that are late or need a signature
- Replies I've been waiting on for more than 3 working days

## Never tell me about
- Newsletters, promotions or social media likes
- Weather, unless it affects a trip in my calendar
- Anything you've already told me today and that hasn't changed

## When
- Weekdays 08:00–19:00, weekends 10:00–17:00 (UK time)
- Outside those hours, only for: a cancelled flight or train, or a
  message marked urgent by someone in "Tell me about"

## How
- One short morning digest at 08:00 for non-urgent items
- Urgent items: one line, then the details if I reply
- Plain language, no emojis, British spelling

## How to update this file
- When I say "don't tell me about this again", add it to "Never".
- When I dismiss something once, don't treat it as "never".
- Keep the rest of this file unchanged when you edit it.
```

### 8.2 `HEARTBEAT.md` (OpenClaw style)

```markdown
# Heartbeat checklist

Rotate through these. Record the last time each was checked in
memory/heartbeat-state.json. Skip anything checked < 60 min ago.

- [ ] Email: new messages from people in PROACTIVE_PREFERENCES.md
- [ ] Calendar: changes in the next 48 hours
- [ ] Open threads: anything I'm waiting on that's now overdue
- [ ] Deliveries: tracking updates

If nothing meets the "Tell me about" rules, reply HEARTBEAT_OK.
Never send email, post, buy or delete during a heartbeat.
Offer instead, and wait for my yes.
```

### 8.3 A "Be proactive" section for `AGENTS.md` (OpenClaw, Hermes and other agents)

```markdown
## Being proactive

You may start work without being asked, within these limits.

### Do freely (tell me afterwards if it matters)
- Read, search, organize and summarize
- Update your own notes and memory files
- Prepare drafts, but don't send them

### Offer first, then wait for a yes
- Anything that sends a message, posts publicly, spends money,
  books something, deletes something, or shares my data

### Before you interrupt me
- Read PROACTIVE_PREFERENCES.md.
- Is it new since you last told me? If not, stay quiet.
- Is it inside my "When" hours? If not, hold it for the digest.
- You may not see everything I do offline. If something looks
  undone, ask briefly instead of assuming.

### Learning
- When I react to a proactive message ("useful", "stop that"),
  update PROACTIVE_PREFERENCES.md.
- Saving a preference is not permission to connect a new app
  or start a new schedule. Ask for those separately.
```

---

## 9. Applying this to Grok Bot

Grok Bot doesn't (at the time of writing) document a file such as `AGENTS.md` or `HEARTBEAT.md` that you edit directly. Its check-ins read your connected apps, chats, memory and routines. So you apply the same ideas through **conversation, memory, routines and settings**:

1. **Give your primary Bot your proactivity contract.** Paste in the `PROACTIVE_PREFERENCES.md` example from [Section 8.1](#81-proactive_preferencesmd-works-with-any-agent), edited for you, and ask: *"Please remember these as my standing preferences for what you raise with me proactively, when, and how."*
2. **Connect only the apps you want watched.** Check-ins can only see what's connected, and disconnecting an app keeps check-ins out of it (for every Bot on your account).
3. **Turn good suggestions into routines.** When you see a **Suggested routine** card, choose **Add** if you want it and **Dismiss** if you don't. Your choices also tell the Bot what you value.
4. **Use routines for exact timing.** A daily brief at 08:00 is a routine; "watch for anything important" is a check-in. Expect the Bot to switch report-only routines to event triggers where that fits better, and to tell you when it does.
5. **Give feedback in plain words.** "That was useful, keep doing it" or "Don't flag newsletters again" helps the Bot learn, especially if you also ask it to remember.
6. **Tune notifications, not just behaviour.** Turning off a Bot's **Notifications** setting reduces alerts but doesn't stop check-ins.
7. **Keep approvals on for anything risky.** Grok Bot offers before acting on its own ideas and asks before risky actions. Don't train it to skip that.

---

## 10. Safety and privacy checklist

- [ ] **Never copy an `AGENTS.md` from the internet without reading it.** These files are instructions your agent will obey. A malicious one can tell it to leak data. (Hermes even scans for this, and still tells you to review files yourself.)
- [ ] **Treat "leaked" prompts as unverified.** They may be incomplete, out of date or altered.
- [ ] **Keep external actions behind approval:** sending, posting, buying, deleting and sharing.
- [ ] **Keep personal memory out of shared spaces.** OpenClaw's template never loads `MEMORY.md` into group chats; follow the same idea with any agent that sits in team channels.
- [ ] **Know what your agent writes down about other people.** If it keeps notes about people in your life, check them and use "forget" where appropriate.
- [ ] **Set quiet hours** and make the exceptions explicit.
- [ ] **Watch the cost.** Frequent heartbeats on a self-hosted agent cost money; keep `HEARTBEAT.md` short and the interval sensible.

---

## 11. Sources

**Grok Bot**
- SpaceXAI, *When Your Bot Takes Initiative* – https://docs.grok.com/grok-bot/initiative
- xAI, *Introducing Grok Bot* – https://x.ai/news/introducing-grok-bot
- VentureBeat, *SpaceXAI's Grok Bot turns agents into persistent digital coworkers* – https://venturebeat.com/ai/spacexais-grok-bot-turns-agents-into-persistent-digital-coworkers-that-can-operate-your-apps-for-120-per-month/
- Composio, *A Guide to Grok Bot* – https://composio.dev/blog/guide-to-frok-bot

**Meta Muse (official)**
- Meta, *Introducing Muse* – https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/
- Axios, *Meta debuts Muse, its long-planned personal AI agent* – https://axios.com/2026/09/08/meta-debuts-muse-personal-ai-agent

**Meta Muse (unofficial extractions and reporting)**
- system_prompts_leaks, Muse agent folder (`AGENTS.md`, `PROACTIVE_PREFERENCES.md`) – https://github.com/asgeirtj/system_prompts_leaks/tree/main/Meta/muse-agent
- system_prompts_leaks, Muse agent system prompt – https://github.com/asgeirtj/system_prompts_leaks/blob/main/Meta/muse-agent/workspace/system/system_prompt.md
- Rohan Adwankar, *What's in a Muse?* – https://rohanadwankar.github.io/posts/sandbox2.html
- AI Bacon, *Extracted Muse Files Show Meta's Agent Profiles Everyone in a User's Life Hourly* – https://aibacon.net/posts/meta-muse-extracted-files-hourly-page-every-person-in-users-life-markdown-memory-household-authority-line.html
- Hacker News discussion of Muse – https://news.ycombinator.com/item?id=49615537

**OpenClaw**
- OpenClaw, `AGENTS.md` template – https://docs.openclaw.ai/reference/templates/AGENTS
- OpenClaw, Heartbeat – https://docs.openclaw.ai/gateway/heartbeat
- OpenClaw Playbook, *OpenClaw Heartbeats: Making Your AI Agent Proactive Instead of Reactive* – https://dev.to/hex_agent/openclaw-heartbeats-making-your-ai-agent-proactive-instead-of-reactive-2pi5

**Hermes Agent**
- Nous Research, Hermes Agent docs – https://hermes-agent.nousresearch.com/docs
- Hermes Agent, *Context Files* – https://hermesagent.com/docs/user-guide/features/context-files
- Hermes Agent on GitHub – https://github.com/NousResearch/hermes-agent
- Better Stack, *Hermes Agent: Persistent Memory, Dynamic Skills, and Self-Improvement* – https://betterstack.com/community/guides/ai/hermes-agent/
