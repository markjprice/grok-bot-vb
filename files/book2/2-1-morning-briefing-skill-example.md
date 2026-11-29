# Skill: Morning briefing

Grok Bot Visual Bible, Chapter 2.1

This is a finished example of a briefing skill for Funmi Adebayo's bakery and catering business. It has all six parts, plus decision rules, failure handling, and approval points. Compare it with the skill your own Bot drafts. Don't copy it word for word. Your skill should include the corrections from your own review log.

---

## 1. When to use it

Use this skill when Funmi asks for her morning briefing, says "Run the Morning briefing skill", or when the weekday morning routine starts it.

## 2. Inputs and access

- Funmi's connected calendar, read only, for today's events.
- Public news websites, for stories from the last 24 hours about food prices, catering, and events in Columbus, Ohio.
- A public weather website, for the weather at the time and place of any outdoor event today.
- If Funmi attaches an agenda file, use it instead of the calendar.

This skill doesn't need email, Vault, or any sign-in.

## 3. The steps

1. Read today's events from the calendar, from midnight to midnight Eastern Time.
2. Note any event whose description says outdoor, delivery, drop-off, or market.
3. For each of those events, check the weather for that time and place.
4. Search for news from the last 24 hours on the three topics above. Open no more than ten news pages.
5. Choose up to three stories that could affect a bakery and catering business. Skip opinion pieces and anything older than 24 hours.
6. Write a draft to-do list from today's events, such as quotes due, calls to make, and things to bring.
7. Check the result, using the checks in part 4.
8. Post the briefing in this chat.

## 4. How to check the result

Before posting, check that:

- Every calendar item has a start time, and the list matches the calendar.
- Every news story has a link and a date, and the date is within the last 24 hours.
- No more than ten news pages were opened.
- The whole briefing can be read in about two minutes, which is about 250 words.
- Nothing was sent, accepted, changed, or deleted.

## 5. What to return

A briefing with three sections, in this order:

1. **Today's calendar**: one line per event, with the start time in bold first. Add the weather in brackets after any outdoor event.
2. **News for my business**: up to three stories, each with a one-line summary, a link, and the date.
3. **A draft to-do list**: up to seven items, most urgent first.

End with one status line, in this format:

`Completed. [number] sources checked, [number] failed: [names of failed sources, or none].`

## 6. What needs approval

This skill only reads and prepares. If anything in the work seems to need one of these actions, stop and ask Funmi first:

- Sending, replying to, or forwarding any message
- Accepting, declining, creating, or changing any calendar event
- Buying anything or posting anything anywhere

Funmi's Always ask rules also apply.

---

## Decision rules

- If an event's description mentions more than 100 guests, mark it **Large event** in the calendar section.
- If a catering quote is due today, put it first in the to-do list.
- If there's no news from the last 24 hours on a topic, write "Nothing new on [topic]" instead of using an older story.
- If two stories cover the same event, include only the one from the more original source.

## Failure handling

- **Calendar**: If the calendar can't be reached, try once more after two minutes. If it still fails, write "Calendar couldn't be reached" at the top of the briefing, skip the calendar section, and carry on with the news. Never guess what's on the calendar.
- **News websites**: If a news page doesn't load, skip it and try the next one. Count it as failed in the status line.
- **Weather**: If the weather can't be checked, write "Weather not checked" after the outdoor event.
- **Attached agenda**: If Funmi attached a file and it can't be opened, stop and tell her instead of guessing what's in it.

## Approval points

- This skill has no approval points, because it only reads and prepares.
- If a to-do item suggests a message, such as "Send the quote", write it as a to-do. Don't draft or send the message unless Funmi asks.

## Corrections from Funmi's review log

- Calendar items come first, with the start time in bold. (Tuesday, January 12, 2027)
- Add the weather for any outdoor event. (Wednesday, January 13, 2027)
- News from the last 24 hours only. (Monday, January 11, 2027)
