# Skill: Bookkeeping preparation

Grok Bot Visual Bible, Chapter 3.3. Example for Funmi Adebayo's bakery and catering business. Replace the text in square brackets, and the sources and rules, with your own.

A Bot can make arithmetic and matching mistakes. I check the totals against my statement, and a qualified bookkeeper or accountant reviews anything filed for tax.

## 1. When to use it

Use this skill when I ask for bookkeeping preparation, or when the routine starts it on the first working day of each month, for the month before.

## 2. Inputs and access

- The bank statement I've downloaded and attached for the month. For a practice run, the attached `bank-statement-2026-12.csv`.
- Receipts: [the folder or inbox where receipts arrive], for the same month. For a practice run, the attached receipt files.
- My supplier contacts: [where it is]. For a practice run, the attached `supplier-contacts.csv`.

Never sign in to my bank to get a statement. If none is attached, stop and ask me for one.

## 3. The steps

1. List every Money out line on the statement.
2. For each line, look for a receipt with the same supplier, the same date (or up to three days later), and the same amount.
3. Mark each line **Matched**, **Amount doesn't match**, **Missing receipt**, or **No receipt needed**.
4. List any receipt that doesn't match a bank line, and any receipt that appears twice.
5. Add up the Money out and Money in columns, and check them against the opening and closing balances.
6. For each Missing receipt, draft a short reminder to the supplier, using the supplier contacts list. If there's no email for a supplier, don't draft one. Add it to my to-do list instead.
7. Check the result, using the checks in part 4.

## 4. How to check the result

Before posting, check that:

- Every Money out line has exactly one mark.
- Opening balance, minus total Money out, plus total Money in, equals the closing balance.
- Every amount is copied exactly from the statement or receipt.
- Nothing was paid, approved, categorized, changed, or sent.

## 5. What to return

1. **Totals:** opening balance, total Money out, total Money in, closing balance, and whether they add up
2. **Exceptions:** Missing receipts, Amount doesn't match, receipts with no bank line, and duplicate receipts, each with the date, supplier, and amounts
3. **Matched:** a table of every matched line, with the receipt file name, so I can check a sample of five
4. **No receipt needed:** lines such as payroll and bank fees
5. **Drafts:** one reminder per supplier with a missing receipt, as draft cards for my approval
6. **For me to do:** anything you couldn't draft, such as a fuel receipt with no supplier email

End with: `Completed. [number] bank lines: [number] matched, [number] missing, [number] don't match, [number] no receipt needed. Totals [add up / don't add up].`

## 6. What needs approval

Supplier reminders are drafts for my approval. Never send one. Never sign in to my bank, pay anything, or change anything in my accounting system.

---

## Decision rules

- Payroll transfers, bank fees, and interest need no receipt.
- If a receipt's amount differs from the bank line by any amount, mark it **Amount doesn't match**, and show both amounts. Don't guess which one is right.
- If the same receipt appears twice, with the same number, date, and amount, match one copy and list the other as a duplicate.
- A receipt paid in cash has no bank line. List it under receipts with no bank line, and don't mark it as a problem.
- Money in lines don't need receipts, but list any refund so my bookkeeper knows about it.

## Failure handling

- If the statement can't be opened, stop and tell me. Never use a statement from an earlier month.
- If a receipt can't be read, list it as "Couldn't read", and don't match it.
- If the totals don't add up, say so at the top, and show your working.
