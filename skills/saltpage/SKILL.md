---
name: saltpage
description: Record, look up, sum up, correct or delete money entries in the user's saltpage books, the business ledger (간편장부) and the household book (가계부). Use when the user says what they sold, bought, spent or earned and wants it written down, shares a receipt or a card or bank statement to record, or asks about sales, costs or spending for a month or a year. Typical requests are "오늘 재료비 3만원 적어줘", "점심 9천원 가계부에", "이번 달 지출 정리해줘", "방금 적은 거 고쳐줘".
---

# saltpage

Two separate books belong to one person. The ledger (간편장부) holds business sales and costs. The household book (가계부)
holds private money.

## Before anything else

Call `get_books` once per conversation. It gives today's date in Korea, the ledgers and the household categories. Work
out "오늘", "어제" and "이번 달" from that date.

If it lists no business, the ledger cannot be used yet: the user registers a business at https://app.saltpage.com
first. The household book works without one.

## Recording

1. Decide the book from what was said. Sales, stock, materials, shop rent and staff pay go to the ledger. Groceries,
   personal meals and home bills go to the household book. One message can hold entries for both.
2. Ask only when the book, the amount or the date cannot be told. When no day is mentioned, use today.
3. Record at once with `add_ledger_entries` or `add_household_entries`, all entries for one book in one call. Do not ask
   for approval of what the user already asked to have written.
4. Answer with what was written: book, date, account or category, and amount.

Details that matter:

- `amount` is all the money that changed hands, VAT included. Send `vat` only when a receipt states it. saltpage works
  out the rest.
- Choose the closest account or category from the listed ones and name it in the answer, so that the user can correct it.
- Leave out payment method, receipt type and counterparty when they were not mentioned. Do not guess them.
- When the answer says that the entries were recorded already, tell the user. Send `record_again` only when they
  really mean a second, identical entry.

## Receipts and statements

Read every row, then record up to 100 entries per call. Leave out transfers between the user's own accounts and
payments of a card bill whose purchases are recorded one by one, as they would count money twice. At the end give
the number of entries and the total, and name the rows that were left out or could not be read.

## Looking up and summing up

- For totals use `get_ledger_summary` or `get_household_summary`. Do not add up a list by hand.
- For single entries use `find_ledger_entries` or `find_household_entries`.
- Ledger sums keep VAT apart from the amounts. Say so when the user compares them with money received or paid.
- Give the figures first, then at most a few remarks on what stands out.

## Correcting and deleting

1. Find the entry first, unless it was written in this conversation. Every edit and delete needs its `version`.
2. Send only the fields that change.
3. When several entries fit the description, show them and ask which one is meant.
4. A deletion is final. Afterwards say what was deleted, so that it can be written again if it was a mistake.

Entries that came from a member's payment keep their account and amount. Those change only in saltpage itself.

## Answering

Answer in the user's language, in Korean by default, and write amounts like 30,000원. Keep tool names, codes and ids out
of the answer.
