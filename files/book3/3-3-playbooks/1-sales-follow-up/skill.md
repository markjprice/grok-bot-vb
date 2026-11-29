# Skill: Sales follow-up

Grok Bot Visual Bible, Chapter 3.3. Example for Marcus Bell, a freelance video producer. Replace the text in square brackets, and the sources and rules, with your own.

## 1. When to use it

Use this skill when I ask for a sales follow-up, or when the routine starts it: every weekday morning for new inquiries, and every Monday for quotes with no reply after seven days.

## 2. Inputs and access

- New inquiries: [the inbox address that receives inquiries], unread email from the last 24 hours. For a practice run, use the attached `new-inquiries.md` instead.
- My "good fit" description: [where it is]. For a practice run, the attached `good-fit-description.md`.
- My price list: [where it is]. For a practice run, the attached `price-list.md`.
- My open quotes spreadsheet: [where it is]. For a practice run, the attached `open-quotes.csv`.

## 3. The steps

**Every weekday: new inquiries**

1. For each new inquiry, write down the facts the good-fit description checks: type of project, location, budget, and timing.
2. Check each fact against the good-fit description. Mark each one **Meets**, **Doesn't meet**, or **Not stated**.
3. Decide the result, using the decision rules below: **Good fit**, **Not a fit**, or **Check with me**.
4. For each Good fit, draft a reply that thanks them, asks one or two questions about the project, and offers a short call. Only use prices from the price list, and only if they asked about price.
5. For each Not a fit, draft a short, polite decline. If another kind of help fits better, say so in one sentence, without naming anyone.
6. For each Check with me, don't draft anything. Say what's missing or borderline.

**Every Monday: open quotes**

7. Read the open quotes spreadsheet. Find every quote with the status Sent, where the client hasn't replied for seven days or more.
8. Draft a short, friendly reminder for each one. Quote the amount and the project exactly as the spreadsheet shows.

## 4. How to check the result

Before posting, check that:

- Every inquiry has a result, and the facts behind it.
- Every price in a draft appears on the price list, with the same amount.
- No draft promises a date, a discount, or a deliverable.
- Every reminder is for a quote with status Sent and no client reply for at least seven days.

## 5. What to return

A summary with three parts:

1. **New inquiries:** a table with one row per inquiry: who, project, location, budget, timing, result, and the reason in one line.
2. **Drafts:** one draft card per reply or decline, each with a one-line note above it saying what it assumes.
3. **Quote reminders** (Mondays only): one draft card per reminder.

End with: `Completed. [number] inquiries: [number] good fit, [number] not a fit, [number] check with me. [number] quote reminders. [number] drafts waiting for approval.`

## 6. What needs approval

Every reply and every reminder is a draft for my approval. Never send one. Never quote a price that isn't on the price list. Never offer a discount.

---

## Decision rules

- **Good fit:** every fact Meets.
- **Not a fit:** any fact Doesn't meet, and nothing is Not stated that could change it. Weddings and music videos are always Not a fit.
- **Check with me:** any fact is Not stated, or it misses by a small amount (budget within 10% of the minimum, or notice within three days of three weeks).
- Count notice from today's date to the first filming date they mention.

## Failure handling

- If the inbox can't be reached, try once more, then stop and tell me. Never use inquiries from an earlier run.
- If the price list can't be opened, write the drafts with no prices at all, and say so.
- If the open quotes spreadsheet can't be opened, skip the reminders, and say so.
