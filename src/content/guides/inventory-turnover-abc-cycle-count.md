---
title: "Inventory Turnover, Days of Supply and an ABC Cycle Count Plan"
seoTitle: "Inventory Turnover, Days of Supply & ABC Cycle Count Guide | StockPar"
description: "How small teams calculate inventory turnover and days of supply, find excess stock and carrying cost, and build an ABC cycle count plan that fits the hours available."
keyword: "inventory turnover abc cycle count"
targetKeyword: "inventory turnover abc cycle count"
publishDate: 2026-12-24
updatedDate: 2026-12-24
draft: false
category: "Stock Control"
readingTime: "9 min read"
readMinutes: 9
featuredToolPath: "/tools/inventory-turnover-calculator/"
featuredTool: "/tools/inventory-turnover-calculator/"
faqs:
  - q: "How do I calculate inventory turnover and days of supply?"
    a: "Inventory turnover equals annual cost of goods sold divided by average inventory. Days of supply equals 365 divided by turnover. With $420,000 of COGS and $68,000 average inventory, turnover is 6.18 and days of supply is 59.1 days."
  - q: "What are ABC inventory classes and how often should they be counted?"
    a: "Class A is roughly the first 80% of cumulative annual usage value, B the next 15% and C the final 5%. A common count schedule is monthly for A, quarterly for B and annually for C, with higher frequency for critical or high-theft items."
  - q: "How many count hours does an ABC plan need?"
    a: "Count hours equal SKUs in each class times counts per year times minutes per count. In the sample plan, 180 SKUs need 504 counts a year and about 126 hours at 15 minutes per count."
  - q: "Should I use revenue or cost of goods sold for turnover?"
    a: "Use cost of goods sold. Revenue inflates turnover, especially for high-margin products, and makes slow stock look more productive than it is. If only revenue is available, multiply by the gross margin to approximate COGS."
---

Stock control has two questions that are easy to confuse: how fast does stock move, and how often should it be counted. Inventory turnover and days of supply answer the first by comparing cost of goods sold with average inventory. ABC classification answers the second by sorting SKUs by cumulative value so count hours go to the items that carry the most risk. Used together, they show whether the stockroom is holding too much, counting the wrong things or both.

This guide walks through a turnover and days-of-supply calculation, an ABC classification, and a cycle count plan sized to a small team's real hours. The free [inventory turnover calculator](/stockpar/tools/inventory-turnover-calculator/) and [ABC cycle count classifier](/stockpar/tools/abc-cycle-count-tool/) follow the same arithmetic.

## Turnover and days of supply

Inventory turnover is annual cost of goods sold divided by average inventory. With $420,000 of COGS and $68,000 of average inventory, turnover is 6.18 turns a year. Days of supply is 365 divided by turnover, which gives about 59 days. In plain terms, the average stock on hand would last about two months at the current sales rate.

Average inventory should reflect the year, not a single year-end count. Use monthly balance snapshots or a simple average of opening and closing inventory. A seasonal business can have a very different inventory level in December and February, and a single count can make turnover look much better or worse than it really is.

## Turning turnover into a target

Suppose the team wants to turn stock eight times a year. Target average inventory is $420,000 divided by eight, or $52,500. Current average inventory is $68,000, so excess inventory is $15,500. At a 22% carrying cost rate, the annual carrying cost of the current average inventory is about $14,960.

That excess is cash that could be released, but it is not all equally easy to recover. Some of it is slow-moving stock. In the example, $6,500, or 9.6% of average inventory, is slow-moving or dead. Clearing that stock may require discounts or write-offs, so the real cash recovery is lower than the full excess figure. Still, putting the number on the page makes the cost of over-ordering visible.

| Metric | Calculation | Example |
| --- | --- | --- |
| Inventory turnover | $420,000 ÷ $68,000 | 6.18 turns |
| Days of supply | 365 ÷ 6.18 | 59.1 days |
| Target inventory | $420,000 ÷ 8 target turns | $52,500 |
| Excess inventory | $68,000 − $52,500 | $15,500 |
| Annual carrying cost | $68,000 × 22% | $14,960 |
| Slow-moving share | $6,500 ÷ $68,000 | 9.6% |

High turnover is not automatically good. If turnover rises because shelves are empty and stockouts are frequent, the business is losing sales rather than becoming more efficient. Pair the turnover number with stockout counts and reorder point checks before changing the buying plan.

## ABC classification by cumulative value

ABC classification starts with annual usage value for every SKU: annual units used multiplied by unit cost. Sort the SKUs from highest annual value to lowest, then calculate a running cumulative share of total value. Class A is the group that makes up roughly the first 80% of cumulative value, B the next 15% and C the final 5%. The thresholds are conventions, not laws; 70/20/10 or 80/15/5 appear in different stockrooms.

Take an item with an annual usage value of $42,000 in a stockroom with $520,000 of total annual usage value. Its value share is 8.1%. If the cumulative share before this item is 62%, the cumulative after the item is 70.1%, which places it in class A. Class A items are counted monthly, so this item is counted 12 times a year. At 25 minutes per count, that is 300 minutes, or five hours a year.

The same stockroom can have 180 SKUs across three classes. In the sample plan, 18 A items at 12 counts each need 216 counts, 42 B items at four counts each need 168 counts and 120 C items at one count each need 120 counts. That is 504 counts a year. At 15 minutes per count, the plan needs about 126 hours a year, or roughly 2.4 hours a week.

## Count hours need to fit the team

A perfect cycle count plan that nobody has time to run is worse than a smaller plan that gets done. Start from the hours the team can protect each week, usually two to four hours, and allocate them to class A first. If the full schedule needs more hours than are available, reduce the frequency for B and C items before touching A.

| ABC class | Value band | Default count frequency | Main purpose |
| --- | --- | --- | --- |
| A | First 80% of cumulative value | Monthly (12/year) | Protect the items that carry most of the value |
| B | Next 15% | Quarterly (4/year) | Catch drift on mid-value stock |
| C | Final 5% | Annually (1/year) | Verify low-value stock once a year |

Critical low-value items do not fit neatly into ABC logic. A $2 gasket that stops a machine or a $1 component that completes a best-selling kit can deserve a monthly count even though it sits in class C by value. Review those items separately and give them a higher frequency or a higher service level in the reorder point calculation.

## A six-step cycle count plan

1. List every SKU with annual units used and unit cost. Multiply to get annual usage value and check the totals.
2. Sort from highest value to lowest and calculate the cumulative value share. Classify at the 80% and 95% thresholds.
3. Decide count frequencies for A, B and C, then adjust for critical, high-theft or bulky items.
4. Estimate count hours with the [ABC cycle count classifier](/stockpar/tools/abc-cycle-count-tool/) and compare them with the hours the team can actually protect.
5. Build the count schedule across the month so no single week carries too many counts. Count A items first.
6. Record counted versus expected quantity and variance. Recount any variance above tolerance before adjusting the ledger.

## Where turnover and counting go wrong

The first mistake is using revenue instead of COGS in the turnover calculation, which makes stock look more productive than it is. The second is averaging inventory from a single year-end count in a seasonal business. The third is counting every SKU on the same schedule, which burns time on low-value items and leaves the high-value stock unchecked.

The fourth is counting without expected quantities, so a variance has no baseline. The fifth is adjusting the ledger after one count without a recount or investigation. A count is a signal; a recount and a short explanation turn it into a correction. The count sheet should record location, expected, counted and variance so the follow-up is obvious.

## Frequently Asked Questions

### How do I calculate inventory turnover and days of supply?

Inventory turnover equals annual cost of goods sold divided by average inventory. Days of supply equals 365 divided by turnover. With $420,000 of COGS and $68,000 average inventory, turnover is 6.18 and days of supply is 59.1 days.

### What are ABC inventory classes and how often should they be counted?

Class A is roughly the first 80% of cumulative annual usage value, B the next 15% and C the final 5%. A common count schedule is monthly for A, quarterly for B and annually for C, with higher frequency for critical or high-theft items.

### How many count hours does an ABC plan need?

Count hours equal SKUs in each class times counts per year times minutes per count. In the sample plan, 180 SKUs need 504 counts a year and about 126 hours at 15 minutes per count.

### Should I use revenue or cost of goods sold for turnover?

Use cost of goods sold. Revenue inflates turnover, especially for high-margin products, and makes slow stock look more productive than it is. If only revenue is available, multiply by the gross margin to approximate COGS.

If you want the stock ledger, reorder points, count sheet and ABC cycle plan in one offline workbook, [get the StockPar Small Stock Inventory Control Kit](/stockpar/pro-kit/). It is $19 once, delivered as an instant download with no monthly fees.
