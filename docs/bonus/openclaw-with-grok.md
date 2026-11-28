# Online Chapter: Run a Grok Agent on Your Own Computer with OpenClaw

Throughout this book, your Bots have worked on a computer that xAI runs for you in the cloud. You don't install anything, you don't maintain anything, and approvals stop a Bot before it sends, buys, or deletes.

Some readers eventually want more control: an assistant that lives on their own computer, answers in the messaging app they already use, and can work with files they keep at home. **OpenClaw** is the best-known free tool for this, and it can use Grok as its "brain". This chapter explains what OpenClaw is, how it differs from Grok Bot, how to connect it to the Grok subscription you already pay for, and how to keep yourself safe while you experiment.

> **Watch out**: OpenClaw is more technical than anything else in this book. You will type a few commands into a terminal window, and you are responsible for keeping the software up to date and secure. If you're happy with Grok Bot, you don't need this chapter. Treat it as an optional next step, not a replacement.

> **Watch out**: At the time of writing in November 2026, OpenClaw releases new versions often, and commands and menu names change. If a step here doesn't match what you see, check the official docs linked at the end of the chapter. 

## Understand what OpenClaw is

OpenClaw is a free, open-source AI agent that you install on your own computer, on a spare machine, or on a rented server. It was previously called Clawdbot and then Moltbot, so you may see those names in older articles and videos.

OpenClaw has three parts:

- **The Gateway** runs in the background on your computer. It receives your messages, keeps track of conversations, and decides which tools to use.
- **Channels** are the apps you use to talk to it, such as Telegram, WhatsApp, Slack, Discord, or Signal. You message it the way you'd message a person.
- **A model** does the thinking. OpenClaw doesn't include an AI model of its own. You connect one, and in this chapter that's Grok.

OpenClaw can also install **skills**, which are add-ons that teach it new tasks, from a community library called **ClawHub**. Skills are powerful, but they're also the biggest risk, as you'll see later in this chapter.

**Figure OC.1 brief:** a left-to-right flow in the style of the book's other chain diagrams: **Your phone (Telegram)** → **Gateway on your computer** → **Grok at xAI** → back to the **Gateway**, which then uses **Tools on your computer** (files, browser) → **Reply on your phone**. Shade the boxes that run on the reader's computer in one colour and the Grok box in another. Caption: "OpenClaw runs on your computer, but every request still goes to Grok at xAI over the internet."

## Know the difference: local agent, cloud brain

Many readers assume that running OpenClaw means running Grok on their own computer. It doesn't. The Gateway, your settings, and the tools run on your machine, but every time OpenClaw needs to think, it sends your request to xAI's servers, just as the Grok app does.

So you still need an internet connection and a Grok subscription or xAI account, your requests still count toward xAI's usage limits, and xAI still receives what you ask. What stays on your computer is the agent itself: your files, your conversation history, and the tools it uses.

| | Grok Bot | OpenClaw with Grok |
|---|---|---|
| Where the agent runs | On a cloud computer xAI runs for you | On your own computer or server |
| Where the thinking happens | Grok, at xAI | Grok, at xAI |
| How you talk to it | Grok Bot apps, and @bot on X where available | Messaging apps such as Telegram or WhatsApp |
| Setup | Sign in and go | Install software and type commands in a terminal |
| Who keeps it secure and updated | xAI | You |
| Built-in approvals before risky actions | Yes | Only what you configure |
| Cost | Included in eligible X subscriptions | Free software; uses your Grok subscription or a paid xAI API key |

> **Good practice**: If someone tells you OpenClaw gives you "Grok for free" or "Grok offline", they're wrong. It's free software that still uses your paid Grok access.

## Decide whether OpenClaw is right for you

OpenClaw suits you if most of these are true:

- You want to message an assistant from an app you already use every day.
- You're comfortable typing a few commands and following technical instructions carefully.
- You have a spare computer, or you're willing to set up a separate user account for the agent.
- You understand that you're responsible for its security.

Stay with Grok Bot if you mainly want reliable, reviewed work in your normal tools, if you share a computer with family members, or if the work involves your main email, banking, or work accounts.

> **Real-world example**: Priya runs a small fictional pottery studio. She uses a Grok Bot for supplier research and newsletter drafts. She sets up OpenClaw on an old laptop in the studio so she can send it a Telegram message from the wheel, such as "Add 'order more glaze' to my shopping list and remind me at 5 p.m.". The laptop has no access to her bank or her main email account.

## Set up OpenClaw with your Grok subscription

You need:

- A computer running macOS, Windows, or Linux that can stay switched on while you use the agent.
- Node.js, the free software OpenClaw runs on.
- An eligible SuperGrok or X Premium subscription. If you'd rather pay per use, you can use an xAI API key instead.
- A Telegram account, which is the simplest channel to set up.

> **Good practice**: Before you start, create a separate user account on the computer for OpenClaw, or use a spare computer. Don't sign in to your main email, bank, or password manager on it.

**Try it now**

To install OpenClaw and connect Grok:

1. Install Node.js from the official site, nodejs.org.
2. Open a terminal window. On a Mac, that's the **Terminal** app. On Windows, it's **PowerShell**.
3. Install OpenClaw from the official source by typing the install command shown on https://openclaw.ai.
4. Start the setup guide by typing:

   ```
   openclaw onboard --install-daemon
   ```

   The `--install-daemon` part tells OpenClaw to keep the Gateway running in the background.
5. When the guide asks you to choose a model provider, choose **xAI/Grok OAuth**. A browser window opens. Sign in with the X account that has your subscription, and approve the request. The approval screen may mention **Grok Build**, which is normal because OpenClaw uses xAI's shared sign-in. 
6. When the guide asks you to connect a channel, choose **Telegram** and follow its steps. You'll create a bot in Telegram using Telegram's own **@BotFather** account and paste the code it gives you into the setup guide. 
7. Pair your Telegram account when the guide asks, so OpenClaw only answers messages from you.

If you're already using OpenClaw with another model and want to add Grok, you don't need to run the whole setup again. Type this instead:

```
openclaw models auth login --provider xai --method oauth
```

Signing in doesn't automatically make Grok your main model if you already have one. To switch, type:

```
openclaw models set xai/grok-4.7
```

**Check the result**

- Send "Hello, which model are you using?" to your new bot in Telegram. It should reply and mention Grok.
- Ask it a question about today's news. Grok can search the web and X from inside OpenClaw, so the answer should mention recent sources.
- Ask a friend to message your bot. If you paired it correctly, it shouldn't respond to them.

## Try three everyday tasks

Start with tasks that only read information or create drafts. Once you trust the setup, move on to tasks that change things.

**Try it now**

1. **A morning briefing.** Send: "Every weekday at 7:30 a.m., send me the weather for Leeds, the three biggest UK news stories, and anything trending on X about pottery." Check the first briefing for accuracy before you rely on it. 
2. **A file helper.** Make a folder called `OpenClaw-Inbox` and put a sample price list in it (use the fictional *Studio-Price-List.xlsx* sample file). Send: "Read the price list in OpenClaw-Inbox and tell me which three items have the lowest margin."
3. **A voice note to a to-do list.** Record a Telegram voice message listing three jobs for tomorrow. Send: "Turn this into a numbered to-do list and save it as tomorrow.md in OpenClaw-Inbox." 

> **Sample files**: *Studio-Price-List.xlsx* 

**Check the result**

- Compare the briefing's news and weather with a trusted source.
- Open the price list and check the three items yourself.
- Open *tomorrow.md* and confirm nothing was added or left out.

> **What to ask next**: "What can you see and change on this computer? List every folder and account you have access to." Use the answer to check that OpenClaw can only reach what you meant it to.

## Stay safe with OpenClaw

Everything you learned about prompt injection in *Chapter 3.7* applies here, with one difference: Grok Bot has xAI's approvals and a cloud computer between your Bot and your life, and OpenClaw doesn't, unless you set up those protections yourself.

The main risks:

- **Malicious skills.** Anyone can publish a skill to ClawHub, and skills can contain hidden instructions or harmful code. Security researchers who audited ClawHub found that roughly one in eight skills they checked was actively malicious. 
- **Prompt injection.** OpenClaw reads messages, web pages, and files as part of its normal work. A hidden instruction in any of them can trick it into doing something you didn't ask for. Because OpenClaw remembers past conversations, a planted instruction can stay in its memory for days.
- **Security holes in OpenClaw itself.** Like any young software, OpenClaw has had serious vulnerabilities that needed fixes. An out-of-date copy is a risk.
- **Fake downloads.** Scammers publish fake "OpenClaw" and "free Grok" downloads that contain malware.

> **Watch out**: Never install a skill just because the agent suggests it, a website recommends it, or a message tells you to. Install only skills you have a specific need for, from publishers you can identify, and read the description and reviews first. If you're unsure, don't install it.

> **Good practice**: Follow these five rules:
> 1. Run OpenClaw on a spare computer or a separate user account.
> 2. Give it its own email address and accounts, never your main ones.
> 3. Keep the pairing and allowlist settings switched on, so only you can message it.
> 4. Update OpenClaw regularly.
> 5. Don't forward messages, emails, or links from strangers to your agent.

**Check the result**

- Confirm that OpenClaw is running under a separate user account or on a separate computer.
- List the skills you've installed and remove any you don't use.
- Check that you're on the latest version.

## When to use which

Use Grok Bot for work that matters: research you'll share, drafts for customers, and anything involving your real accounts. Its approvals and xAI's maintenance are worth a lot.

Use OpenClaw for personal convenience tasks where a mistake is cheap, such as reminders, briefings, and tidying files in one folder, especially when messaging from your phone is the main attraction.

Many readers will find they don't need OpenClaw at all. That's a perfectly good result of reading this chapter.

> **Learn more online**:
> - OpenClaw's guide to using Grok: https://docs.openclaw.ai/providers/xai
> - OpenClaw's official site and install instructions: https://openclaw.ai
> - TechRadar's plain-language overview of OpenClaw security risks: https://www.techradar.com/pro/here-are-the-openclaw-security-risks-you-should-know-about
