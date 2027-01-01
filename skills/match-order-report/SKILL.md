---
name: match-order-report
description: Compare an order, returns or settlement report from Amazon, Flipkart, Shopify or another store with the brand's Hypedrive enrollments, to find orders that were cancelled, returned or refunded. Use when the person shares such a file, or asks whether creators kept what they ordered.
---

1. Read the file. Find the columns for the order id, status and amount. Ask only if two columns could be the
   order id.
2. Find when the store made the report. If the file does not say, ask. Never use the current time for an old file.
3. Call `match_order_report` with every row:
   - the order id exactly as written, as text. Spreadsheets turn long ids into numbers; if they end in zeros or show an E, ask for the
     original file;
   - a status you cannot place is `other`;
   - amounts in paise: ₹1,250 is 125000. Leave the amount out when the report has none;
   - at most 200 rows per call, all rows of one order in the same call, one store per call.
4. Add up what the calls gave and check that `rows_received` equals the rows you read. Say it when it does not.

Answer with: the enrollments with a warning first, each with creator or order id, what stands against it and its
link; then how many matched with nothing against them. Orders that were not found are normal: most are not
creators' orders. One line is enough for them.

It leaves a warning on the enrollment for the reviewer. It decides nothing and tells no creator.
