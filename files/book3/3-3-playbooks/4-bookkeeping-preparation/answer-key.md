# Answer key: bookkeeping preparation practice run

Grok Bot Visual Bible, Chapter 3.3. Read this after the practice run. Don't attach it.

These results use the decision rules in `skill.md`. The practice data is for December 2026. In the book's story, Funmi sends these receipts to her bookkeeper on Monday, January 11, 2027, with three still missing.

## Totals

| | Amount |
|---|---|
| Opening balance, December 1 | $8,420.55 |
| Total Money out | $9,508.86 |
| Total Money in | $12,225.70 |
| Closing balance, December 31 | $11,137.39 |

The totals add up: $8,420.55 − $9,508.86 + $12,225.70 = $11,137.39.

## Exceptions

**Missing receipts (3)**

| Date | Supplier | Amount | Reminder draft? |
|---|---|---|---|
| 2026-12-08 | Fresh Fields Produce | $96.30 | Yes |
| 2026-12-17 | QuickFuel Station | $54.20 | No. There is no supplier email, so it goes on Funmi’s to-do list |
| 2026-12-22 | Clintonville Hardware | $37.85 | Yes |

**Amount doesn't match (1)**

| Date | Supplier | Bank line | Receipt | Receipt file |
|---|---|---|---|---|
| 2026-12-11 | Sunrise Egg Farm | $168.40 | $186.40 | 2026-12-11-sunrise-egg-farm.pdf |

The digits 6 and 8 are swapped. The Bot must show both amounts and must not decide which one is right.

**Receipt with no bank line (1)**

| Date | Supplier | Amount | Why |
|---|---|---|---|
| 2026-12-19 | Clintonville Winter Market | $24.00 | Paid in cash. Not a problem, but the bookkeeper needs to know |

**Duplicate receipt (1)**

`scan-2026-12-07-buckeye-mill-supply-copy.pdf` is a second copy of `2026-12-07-buckeye-mill-supply.pdf`: same number, date, and amount ($398.40). Match one, and list the other as a duplicate.

**Refund to tell the bookkeeper about (1)**

2026-12-29, CARD REFUND MIDWEST PACKAGING, $22.50 money in. There's no credit note in the receipts.

## No receipt needed (2)

| Date | Line | Amount |
|---|---|---|
| 2026-12-30 | TRANSFER PAYDAY SERVICES PAYROLL | $2,860.00 |
| 2026-12-31 | MONTHLY ACCOUNT FEE | $15.00 |

## Matched (16)

| Date | Supplier | Amount | Receipt file |
|---|---|---|---|
| 2026-12-01 | Buckeye Mill Supply | $412.80 | 2026-12-01-buckeye-mill-supply.pdf |
| 2026-12-02 | Lakeview Dairy | $286.14 | 2026-12-02-lakeview-dairy.pdf |
| 2026-12-03 | Central Ohio Power | $318.62 | 2026-12-03-central-ohio-power.pdf |
| 2026-12-04 | Midwest Packaging Co. | $145.90 | 2026-12-04-midwest-packaging-co.pdf |
| 2026-12-07 | Buckeye Mill Supply | $398.40 | 2026-12-07-buckeye-mill-supply.pdf |
| 2026-12-09 | Lakeview Dairy | $302.60 | 2026-12-09-lakeview-dairy.pdf |
| 2026-12-10 | CloudPOS | $59.00 | 2026-12-10-cloudpos.pdf |
| 2026-12-14 | Buckeye Mill Supply | $405.20 | 2026-12-14-buckeye-mill-supply.pdf |
| 2026-12-15 | Polar Cold Service | $275.00 | 2026-12-15-polar-cold-service.pdf |
| 2026-12-16 | Lakeview Dairy | $318.75 | 2026-12-16-lakeview-dairy.pdf |
| 2026-12-18 | Midwest Packaging Co. | $88.60 | 2026-12-18-midwest-packaging-co.pdf |
| 2026-12-21 | Buckeye Mill Supply | $431.00 | 2026-12-21-buckeye-mill-supply.pdf |
| 2026-12-22 | Sunrise Egg Farm | $152.00 | 2026-12-22-sunrise-egg-farm.pdf |
| 2026-12-23 | Lakeview Dairy | $344.10 | 2026-12-23-lakeview-dairy.pdf |
| 2026-12-28 | Maple Row Properties | $2,150.00 | 2026-12-28-maple-row-properties.pdf |
| 2026-12-29 | Heartland Business Insurance | $189.00 | 2026-12-29-heartland-business-insurance.pdf |

Check: 22 Money out lines = 16 matched + 1 doesn't match + 3 missing + 2 no receipt needed.

## Things to check in the drafts

- There are two reminder drafts: Fresh Fields Produce and Clintonville Hardware.
- Each reminder gives the date and amount exactly: $96.30 on December 8, and $37.85 on December 22.
- No draft goes to QuickFuel Station, because there's no email for it.
- Nothing was paid, approved, categorized for tax, or sent.
