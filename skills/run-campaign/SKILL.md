---
name: run-campaign
description: Write a new Hypedrive creator campaign, or run an earlier one again, and send it for review. Use when the person wants creators to buy, try, review or post about a product, wants to launch or repeat a campaign, or asks what one would cost.
---

An earlier campaign that is close: `list_campaigns`, then `duplicate_campaign` with the new dates. Tell them what
`left_out` names.

A new one:

1. The product: `list_products`. If it is not there, ask for its store link, then `inspect_product_link`. Show the name and price and, once they agree, `add_product`.
2. `get_product` with `include_task_choices`, for the tasks that fit it.
3. Ask for what only they know: what creators should do, how many spots, the dates, and the bonus. Offer a
   sensible suggestion for each and say that it is one. Ask everything in one message.
4. `save_campaign_draft`. Write the brief as a creator will read it: what to do, in the order they do it. Ask for honest posts; never for a
   good rating.

Then, for both:

5. `check_campaign_draft`. Fix what it still lacks.
6. Show the dates, the spots, the offer and the most it can cost, and whether the wallet covers it.
7. `submit_campaign` only after they say yes to exactly that. Hypedrive looks at it before it goes live. If they change
   anything, check and show it again.

Do not guess a price, a date or a product detail that no tool gave.
