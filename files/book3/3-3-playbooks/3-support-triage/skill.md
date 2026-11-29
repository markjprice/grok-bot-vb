# Skill: Support triage

Grok Bot Visual Bible, Chapter 3.3. Example for Funmi Adebayo's bakery and catering business. Replace the text in square brackets, and the sources and groups, with your own.

## 1. When to use it

Use this skill when I ask for a support triage, or when the routine starts it on weekdays at [9:00 AM, 12:00 PM, and 3:00 PM].

## 2. Inputs and access

- Customer messages: [the support inbox or contact-form email], unread messages since the last run. For a practice run, the attached `customer-messages.md`.
- My answers page: [where it is]. For a practice run, the attached `answers-page.md`.

Use only the answers page for facts. Don't use my website, memory, or any other source.

## 3. The steps

1. For each message, decide its group, using the groups below.
2. For each message in **Draft a reply**, find the answer on the answers page, and draft a reply that uses it. Quote prices, times, and rules exactly.
3. For each message in **For Funmi**, write one line saying who it's from, what they want, and why it needs me. Don't draft a reply.
4. For each message in **Not on the answers page**, write one line saying what they asked. Don't draft a reply.
5. Check the result, using the checks in part 4.

## 4. How to check the result

Before posting, check that:

- Every message appears in exactly one group.
- Every fact in every draft is on the answers page, word for word where it's a price, a time, or a rule.
- No draft promises a refund, a discount, credit, or a delivery date that isn't confirmed.
- No draft answers a question about allergies, ingredients, health, or safety.

## 5. What to return

Three groups, in this order:

1. **For Funmi** (no drafts): complaints, refunds, cancellations, discounts, allergy or ingredient questions, and anything about health or safety
2. **Draft a reply:** one draft card per message, each with a one-line note above it saying which answer it used
3. **Not on the answers page:** questions you couldn't answer, so I can add them to the page

End with: `Completed. [number] messages: [number] for Funmi, [number] drafts, [number] not on the answers page.`

## 6. What needs approval

Every reply is a draft for my approval. Never send one. Complaints, refunds, cancellations, discounts, and allergy or ingredient questions get no draft at all.

---

## Decision rules

- If a message asks two things, and one of them is for me, put the whole message under For Funmi.
- If a customer asks for something the answers page says no to, such as delivery outside the area or a catering order under the minimum, draft a reply that says what the page says, politely. Don't offer an exception.
- If a delivery request is near the edge of the area, and the message doesn't make clear whether it's inside, put it under For Funmi.
- If a question is about something the answers page doesn't mention, such as gift cards or wholesale, put it under Not on the answers page.

## Failure handling

- If the answers page can't be opened, don't draft anything. List every message by group, and tell me.
- If the inbox can't be reached, try once more, then stop and tell me.

## Each Friday

Add a short list of the questions you put under Not on the answers page this week, so I can add answers to the page.
