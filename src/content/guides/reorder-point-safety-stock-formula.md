---
title: "Reorder Point and Safety Stock: The Formula Small Teams Actually Use"
seoTitle: "Reorder Point & Safety Stock Formula for Small Teams | StockPar"
description: "A practical reorder point and safety stock guide for small stockrooms: lead-time demand, demand and lead-time variation, service levels, stock cover and how to pair the result with EOQ and par levels."
keyword: "reorder point safety stock formula"
targetKeyword: "reorder point safety stock formula"
publishDate: 2026-12-24
updatedDate: 2026-12-24
draft: false
category: "Reorder Control"
readingTime: "9 min read"
readMinutes: 9
featuredToolPath: "/tools/reorder-point-calculator/"
featuredTool: "/tools/reorder-point-calculator/"
faqs:
  - q: "What is the reorder point formula?"
    a: "Reorder point equals daily use times lead time plus safety stock. Safety stock equals the service-level z-score times the square root of the combined demand and lead-time variance: lead time × demand SD squared plus daily use squared × lead-time SD squared."
  - q: "What service level should a small stockroom use?"
    a: "95% is a sensible default for most items, with 99% for critical or high-margin items and 90% for low-risk or cheap items. A higher service level needs more safety stock and ties up more cash."
  - q: "Should lead-time variation be included in safety stock?"
    a: "Yes, when delivery dates vary. A supplier who sometimes arrives a week late needs more safety stock than a supplier with the same average lead time who always arrives on the expected day. The variance term captures that difference."
  - q: "How do reorder point and EOQ fit together?"
    a: "The reorder point answers when to order; EOQ answers how much to order. Use the reorder point as the trigger, round the EOQ to the supplier's pack size and set the par or order-up-to level for the review period."
---

A reorder point is the stock level that starts the next order. Set it too low and the shelf runs out while the delivery is still on the road. Set it too high and cash sits in boxes that will not move for months. The useful formula sits between those two failures: expected demand during the lead time plus a safety buffer for the fact that daily use and delivery dates both vary.

This guide walks through the reorder point and safety stock calculation for a real SKU, compares service levels, and shows how to pair the trigger with an order quantity and par level. The free [reorder point and safety stock calculator](/stockpar/tools/reorder-point-calculator/) and [EOQ and par level estimator](/stockpar/tools/eoq-par-estimator/) follow the same math.

## The formula in two parts

The first part is lead-time demand. If a SKU sells 18 units a day and the supplier takes nine days to deliver, the stock expected to be consumed while the order is in transit is 162 units. That number alone would be the reorder point if demand and lead time were perfectly steady.

They are not perfectly steady, so the second part adds safety stock. Safety stock uses the service-level z-score and the combined variance of daily demand and lead time. For the example, daily demand standard deviation is five units and lead-time standard deviation is two days. The demand variance term is nine days times five squared, or 225. The lead-time variance term is 18 squared times two squared, or 1,296. The combined variance is 1,521, and its square root is about 39 units. At a 95% service level, z is 1.65, so safety stock is about 64.4 units.

Add the two parts: 162 plus 64.4 gives a reorder point of 226.4 units. If current stock is 120 units, the order should be placed now. At 18 units a day, 120 units is about 6.7 days of cover, well short of the nine-day lead time.

## Service levels compared

| Service level | z-score | Safety stock | Reorder point | Trade-off |
| --- | --- | --- | --- | --- |
| 90% | 1.28 | 49.9 units | 211.9 units | Less cash in stock, more stockout risk |
| 95% | 1.65 | 64.4 units | 226.4 units | Balanced default for most small teams |
| 99% | 2.33 | 90.9 units | 252.9 units | More protection for critical items, more cash tied up |

The three rows use the same demand and lead-time variation. Moving from 90% to 99% adds about 41 units of safety stock per SKU. Across fifty SKUs, that is a meaningful amount of shelf space and cash, so the service level should be chosen per item rather than applied as one company-wide setting.

## Why lead-time variation matters

A supplier who always takes 21 days has a long lead time but low variation. A supplier who usually takes 7 days but sometimes takes 14 has a shorter average and much higher variation. The formula treats them differently: the long lead time raises lead-time demand, while the unreliable delivery raises safety stock through the lead-time variance term.

This matters when a supplier changes or a shipping route is disrupted. A SKU that was stable at a 95% service level can start stockouting without any change in sales, simply because deliveries became less predictable. Recalculating the reorder point after a few late deliveries is a cheap way to catch the problem before it reaches customers.

## How to get realistic inputs

Daily use should come from recent history, usually the last 8–12 weeks, excluding one-off bulk orders. If the item is seasonal, use the daily rate for the season you are planning, not the annual average. Lead time should be the real calendar time from order to shelf, including order day, transit and receiving.

Demand standard deviation is the item's day-to-day swing around the average. A quick estimate from a usage sheet is often enough: if daily use averages 18 and typically ranges from 10 to 26, a standard deviation near 5 is a reasonable start. Lead-time standard deviation can come from delivery logs or a simple three-bucket estimate: always on time (0–1 day), sometimes late (2–4 days) or unreliable (5+ days). Recalculate both after a few months of actual data.

## Pair the trigger with an order quantity

The reorder point tells you when to order. It does not tell you how much. That is where EOQ and par level come in. For an item with annual demand of 6,480 units, an order cost of $45, a unit cost of $8 and a 22% holding rate, the raw EOQ is about 576 units. Rounded to a 12-unit pack, that is 48 packs or 576 units, about 11.3 orders a year.

The par level for the same item is daily use times lead time plus safety stock: 17.75 times 9 plus 120, or about 279.8 units. If the team reviews the item every 14 days, the order-up-to level is 17.75 times 23 plus 120, or about 528.3 units. Set the trigger and target together so an order brings stock back to a healthy level rather than just above the trigger.

## A six-step reorder setup

1. Enter recent daily use, real lead time, demand variation, lead-time variation and a service level in the [reorder point calculator](/stockpar/tools/reorder-point-calculator/).
2. Compare the reorder point with current stock and stock cover. If stock is already below the trigger, place the order before moving to the next SKU.
3. Enter annual demand, order cost, unit cost, holding rate, pack size and review period in the [EOQ and par level estimator](/stockpar/tools/eoq-par-estimator/).
4. Round the EOQ to whole supplier packs and check it against shelf space and cash.
5. Set the par level or order-up-to level in the stock ledger so the next order quantity is clear.
6. Review the numbers when daily use, supplier lead time or pack size changes, and after any stockout or late delivery.

## Frequently Asked Questions

### What is the reorder point formula?

Reorder point equals daily use times lead time plus safety stock. Safety stock equals the service-level z-score times the square root of the combined demand and lead-time variance: lead time × demand SD squared plus daily use squared × lead-time SD squared.

### What service level should a small stockroom use?

95% is a sensible default for most items, with 99% for critical or high-margin items and 90% for low-risk or cheap items. A higher service level needs more safety stock and ties up more cash.

### Should lead-time variation be included in safety stock?

Yes, when delivery dates vary. A supplier who sometimes arrives a week late needs more safety stock than a supplier with the same average lead time who always arrives on the expected day. The variance term captures that difference.

### How do reorder point and EOQ fit together?

The reorder point answers when to order; EOQ answers how much to order. Use the reorder point as the trigger, round the EOQ to the supplier's pack size and set the par or order-up-to level for the review period.

If you want the stock ledger, reorder points, count sheet and ABC cycle plan in one offline workbook, [get the StockPar Small Stock Inventory Control Kit](/stockpar/pro-kit/). It is $19 once, delivered as an instant download with no monthly fees.
