# Skill: Monthly review

Grok Bot Visual Bible, Chapter 3.6

Ask your chief of staff to save this skill, then create a routine that runs it on the first Monday of each month. Replace the text in square brackets first. The skill prepares a checklist. It doesn't change anything. You decide what to do.

---

## 1. When to use it

Use this skill when I ask for my monthly review, say "Run the Monthly review skill", or when the routine starts it on the first Monday of each month at [9:00 AM].

## 2. Inputs and access

- My list of Bots, their jobs, routines, and run history. As my primary Bot, you can answer questions about all my Bots.
- Each Bot's memory, by asking each Bot what it remembers about me.
- My usage meter readings for the last four weeks, which I'll paste into the chat, or which you can find in my notes: [where I keep my weekly readings].
- My list of accounts the Bots can use, from Chapter 1.6: [where I keep it].
- My Always ask rules, under Settings | Permissions.

This skill doesn't need any sign-in, and doesn't use any website.

## 3. The steps

Prepare a checklist with one section for each of these seven checks:

1. **Usage:** List my weekly meter readings for the last four weeks. Say whether usage is rising. Name up to two routines that could run less often, with a one-sentence reason for each.
2. **Results:** For each routine, list how many times it ran last month and how many runs failed. Ask me whether I read and used its results.
3. **Roster:** List every Bot, its label, and its one job. Flag any Bot with no clear job, two jobs, or no runs or messages last month.
4. **Access:** List every connected app, Vault item, and website sign-in you know about, and which Bots use each one. Flag any that no Bot used last month.
5. **Rules:** List my Always ask rules. List any action I approved by hand three or more times last month, and ask whether it should have its own Always ask rule. Flag any Allow without asking rules.
6. **Memory:** Ask each Bot what it remembers about me and its job. List anything that looks out of date or wrong.
7. **Sharing:** List any templates or Team Bots I've shared. Ask whether each one is still needed.

## 4. How to check the result

Before sending the checklist, check that:

- Every Bot and every routine appears.
- Every number, such as a meter reading or a run count, comes from a source I can check, and says where it came from.
- Every suggestion is labeled as a suggestion.
- Nothing was paused, changed, deleted, or removed.

## 5. What to return

One message with:

- A heading: "Monthly review: [month and year]"
- The seven sections, in the order above, each as a short checklist with a box for me to tick
- At the end, up to three suggested actions, most important first, each labeled "Suggestion"
- A last line in this format: `Completed. [number] Bots, [number] routines, [number] items flagged.`

## 6. What needs approval

This skill only reads and prepares. Never pause, change, or delete a routine, remove an app, delete a Vault item, sign out of a website, change a rule, edit a Bot's memory, or delete a template. If I ask you to make one of these changes after I've read the checklist, it still needs my approval.

---

## Failure handling

- If a Bot doesn't answer about its memory after two tries, list it under Memory as "Didn't answer", and carry on.
- If I haven't given you my meter readings, ask me for them once. If I don't answer, write "Readings not provided" under Usage, and carry on.
- If you can't see a list, such as Vault items, say so instead of guessing.
